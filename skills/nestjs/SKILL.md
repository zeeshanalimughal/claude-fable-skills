---
name: nestjs
description: NestJS patterns — modules, dependency injection, DTO validation, guards/interceptors/filters, Mongoose integration, config, and testing. Use when building or reviewing NestJS applications, structuring Nest modules, or debugging DI and request-lifecycle issues.
---

# NestJS

Nest's value is enforced structure: modules bound by DI, thin controllers, and a typed request pipeline. Fight the framework and you get Java-flavored spaghetti; follow its grain and codebases stay navigable at scale.

## Structure — feature modules, thin layers

```
src/
  orders/
    orders.module.ts
    orders.controller.ts     # HTTP only: route, DTO in, call service, result out
    orders.service.ts        # business logic — framework-light, testable
    orders.repository.ts     # data access only (Mongoose models live here)
    dto/create-order.dto.ts
    schemas/order.schema.ts
  common/                    # guards, interceptors, filters, pipes, decorators shared app-wide
  config/                    # typed configuration
  app.module.ts              # composition root: imports feature modules
  main.ts                    # bootstrap: global pipes/filters, shutdown hooks, listen
```

- **One module per business feature**, exporting only its service(s). Other modules import the module — never deep-import another feature's internals (that's how invisible coupling and circular deps start).
- **Controllers stay skinny**: no business logic, no direct model access. Controller = translation layer (HTTP ↔ domain). If a controller method has an `if` about business rules, it belongs in the service.
- Services own logic; repositories own queries. The repository layer keeps Mongoose specifics (aggregations, `.lean()`, session handling) out of business code and makes services testable with a simple mock.

## Dependency injection — the rules

- Constructor injection everywhere: `constructor(private readonly ordersService: OrdersService) {}`. Never `new Something()` for anything with dependencies — un-injected construction is untestable and skips Nest's lifecycle.
- **"Nest can't resolve dependencies of X"** — the everyday error, always one of: (1) the provider isn't in this module's `providers` or `imports`' exports; (2) the providing module forgot `exports: [TheService]`; (3) circular module imports. Read the error's chain — it names the exact missing token.
- **Circular dependencies**: `forwardRef()` works but is a design smell — two services needing each other usually hide a third concept. Extract the shared piece into its own module, or invert with events (`@nestjs/event-emitter`) for "when X happens, Y reacts" flows.
- Injection scopes: default singleton is right ~99% of the time. `Scope.REQUEST` instantiates the provider (and everything injecting it!) per request — real performance cost, use only with a measured need; prefer `AsyncLocalStorage`/CLS for request context (requestId, current user) instead.
- Non-class dependencies via tokens: `{ provide: "STRIPE", useFactory: ... }` + `@Inject("STRIPE")` — wrap third-party SDKs this way so tests can substitute them.

## Validation — DTOs as the boundary contract

```ts
// main.ts — global, once:
app.useGlobalPipes(new ValidationPipe({
  whitelist: true,               // strips unknown fields (mass-assignment defense)
  forbidNonWhitelisted: true,    // ...or rejects them loudly (stricter; pick one)
  transform: true,               // plain JSON -> typed DTO instances, coerces params
}));
```

```ts
export class CreateOrderDto {
  @IsMongoId() userId: string;
  @IsInt() @Min(1) quantity: number;
  @IsEnum(PaymentMethod) paymentMethod: PaymentMethod;
  @ValidateNested({ each: true }) @Type(() => OrderItemDto) items: OrderItemDto[];
}
```

- **Every mutation endpoint takes a DTO with decorators.** An undecorated DTO field passes *anything* through — decorate every field or it isn't validated (this silent hole is the #1 Nest security review finding). `whitelist: true` is your backstop.
- Route params: validate too — `@Param("id", ParseObjectIdPipe)` (custom 5-liner) turns garbage ids into 400s instead of Mongoose CastError 500s.
- Response shaping: don't return Mongoose documents raw (leaks `__v`, password hashes, internal fields). Use response DTOs / `ClassSerializerInterceptor` with `@Exclude`/`@Expose`, or map explicitly in the service. Deciding your API shape by whatever the DB returns is how internals become contracts.
- DTO (wire shape, validated) ≠ schema (storage shape) — keep them separate classes even when they look similar today; they diverge, and sharing one class welds your API to your database.

## Request lifecycle — know the order

`middleware → guards → interceptors (pre) → pipes → handler → interceptors (post) → exception filters`

- **Guards** = authn/authz (`JwtAuthGuard` global via `APP_GUARD`, `@Public()` decorator to opt out explicitly — secure by default, public by exception). Object-level authz (does this user own this order?) belongs in the service with the data, not the guard.
- **Interceptors** = cross-cutting wrapping: logging with timing, response envelope, caching, timeouts.
- **Pipes** = transform/validate input (ValidationPipe above).
- **Exception filters** = one global filter mapping errors to your API's error envelope (see `api-design`): known `HttpException`s pass through; domain errors (`OrderNotFoundError`) map to their status; Mongo `E11000` → 409; unknown → 500 logged with requestId, generic body out. Services throw domain/`HttpException` errors — they never touch `res`.

## Mongoose integration (@nestjs/mongoose)

- `MongooseModule.forRootAsync` (config-driven) once in `AppModule`; `MongooseModule.forFeature([{ name: Order.name, schema: OrderSchema }])` per feature module; inject with `@InjectModel(Order.name) private orderModel: Model<OrderDocument>` — inside the repository only.
- All the `mongodb` skill's rules apply (atomic operators, `.lean()` reads, ESR indexes, no `find(req.query)`).
- Transactions: `@InjectConnection()` + `connection.startSession()` in the service orchestrating the multi-write; pass the session down through repository method params.

## Config — typed, validated, injected

- `ConfigModule.forRoot({ isGlobal: true, validate })` with a validation schema (Joi or class-validator on an Env class) — **boot fails loudly on missing/invalid env**, not at 3am on first use.
- Consume via `ConfigService` (or typed `registerAs` namespaces) — never `process.env.X` in feature code.

## Testing

- **Unit-test services with hand-rolled mocks of their repositories** — fast, no framework:
  `new OrdersService(mockRepo as any)` or `Test.createTestingModule({...}).overrideProvider(OrdersRepository).useValue(mock)`.
- **E2E-test controllers** through HTTP (`supertest` against `app.getHttpServer()`) with a real or in-memory Mongo (`mongodb-memory-server`) — this is where DTO validation, guards, filters, and serialization actually get exercised; unit tests can't see a missing `@IsInt()`.
- Apply the same global pipes/filters in the test app as in `main.ts` (extract a `configureApp(app)` helper both call) — otherwise tests pass against an app that doesn't exist in prod.
- Don't test Nest's DI wiring itself; test behavior through it.

## Production notes

- `main.ts`: `app.enableShutdownHooks()` (graceful SIGTERM for deploys), `helmet`, CORS allowlist, body size limits, global prefix/versioning (`app.enableVersioning()`).
- Logging: replace the default logger with pino (`nestjs-pino`) — structured JSON + automatic request logging with requestIds (see `error-handling`).
- Background work: `@nestjs/schedule` for cron (single-instance guard needed if you scale out — see `concurrency`), BullMQ (`@nestjs/bullmq`) for real queues; job handlers idempotent, always.
- Lifecycle hooks (`OnModuleInit`, `OnApplicationShutdown`) for warming caches and closing connections — not top-level awaits in random providers.
- Avoid the decorator-soup trap: if a controller method has 9 decorators and no one can say what order they run in, extract/compose custom decorators (`applyDecorators`) with names that state intent.
