<objective>
Set up the foundational backend architecture for a production-ready crypto tax calculation platform similar to Koinly.io. This system must handle CSV imports from various crypto exchanges, process transactions, calculate tax liabilities across multiple countries, and optimize for maximum tax refunds.

This is the foundation for a full production application that will handle sensitive financial data, so security, scalability, and maintainability are critical.
</objective>

<context>
You're building a new crypto tax platform from scratch using React + Node.js stack. The backend needs to support:
- Multi-country tax rules (US, EU, UK, Canada, Australia, etc.)
- CSV imports from major exchanges (Coinbase, Binance, Kraken, etc.) plus custom CSV mapping
- API integrations with exchanges as primary data source
- Complex tax calculations with optimization strategies (FIFO, LIFO, HIFO, specific identification)
- Transaction normalization across different data formats
- Hybrid database approach for performance and flexibility

This prompt focuses on the backend architecture, project structure, and core infrastructure.
</context>

<requirements>
1. **Project Structure**: Set up a monorepo or well-organized multi-package structure
2. **Backend Framework**: Node.js/Express or NestJS with TypeScript
3. **Database**: PostgreSQL for relational data (users, transactions, tax reports) + Redis for caching and job queues
4. **Authentication**: JWT-based auth with refresh tokens, secure session management
5. **API Design**: RESTful API with versioning, comprehensive error handling
6. **Job Queue**: Bull or BullMQ for background processing (CSV parsing, tax calculations)
7. **Testing Setup**: Jest or Vitest with test database configuration
8. **Environment Configuration**: Proper env management for dev/staging/production
9. **Logging**: Structured logging with Winston or Pino
10. **Documentation**: API documentation setup (Swagger/OpenAPI)
</requirements>

<implementation>
Follow these steps sequentially:

1. **Initialize Project**:
   - Create package.json with all necessary dependencies
   - Configure TypeScript with strict settings
   - Set up ESLint and Prettier for code quality

2. **Database Schema Design**:
   - Design PostgreSQL schema for: users, portfolios, transactions, exchange_connections, tax_reports, countries, tax_rules
   - Create initial migration files
   - Set up Prisma or TypeORM as the ORM
   - Include proper indexing strategy for performance

3. **Core Backend Structure**:
   ```
   backend/
   ├── src/
   │   ├── modules/
   │   │   ├── auth/          # Authentication & authorization
   │   │   ├── users/         # User management
   │   │   ├── portfolios/    # Portfolio management
   │   │   ├── transactions/  # Transaction processing
   │   │   ├── imports/       # CSV/API import system
   │   │   ├── tax/           # Tax calculation engine
   │   │   └── reports/       # Report generation
   │   ├── common/
   │   │   ├── config/        # Configuration
   │   │   ├── middleware/    # Express middleware
   │   │   ├── decorators/    # Custom decorators
   │   │   └── utils/         # Utility functions
   │   ├── database/          # Database config & migrations
   │   └── main.ts            # Application entry point
   ```

4. **Security Implementation**:
   - Set up helmet, cors, rate limiting
   - Input validation with Joi or Zod
   - SQL injection prevention (parameterized queries)
   - XSS protection
   - Secure password hashing with bcrypt
   - Environment variable validation

5. **Infrastructure Services**:
   - Redis connection setup for caching
   - Bull queue configuration for background jobs
   - Email service integration (for reports, notifications)
   - File storage service (S3-compatible for CSV uploads)

6. **Error Handling & Logging**:
   - Global error handler middleware
   - Custom exception classes for different error types
   - Request/response logging
   - Performance monitoring hooks

**Why these architectural decisions matter**:
- TypeScript provides type safety critical for financial calculations
- Job queues prevent timeout issues when processing large CSV files
- Redis caching dramatically improves performance for repeated tax calculations
- Proper error handling ensures users never see raw error messages that could expose security issues
- Database indexing is essential because tax calculations involve joining thousands of transaction records
</implementation>

<database_schema>
Design comprehensive PostgreSQL schema including:

**Core Tables**:
- `users`: id, email, password_hash, created_at, subscription_tier
- `portfolios`: id, user_id, name, default_fiat_currency
- `transactions`: id, portfolio_id, type (buy/sell/transfer/income), asset, amount, price, fee, timestamp, exchange, raw_data
- `exchange_connections`: id, user_id, exchange_name, api_key_encrypted, last_sync
- `tax_reports`: id, portfolio_id, tax_year, country_code, total_gain_loss, generated_at, report_file_url
- `cost_basis_lots`: id, transaction_id, asset, quantity, cost_basis, acquisition_date, method (FIFO/LIFO/HIFO)
- `tax_rules`: id, country_code, rule_type, rule_data (JSON), effective_from

**Considerations**:
- Add proper foreign keys and cascading rules
- Create indexes on frequently queried fields (user_id, portfolio_id, timestamp, asset)
- Use JSONB for flexible data like raw_data and rule_data
- Implement audit logging tables for sensitive operations
</database_schema>

<api_endpoints>
Define initial API structure (implement stubs, full logic comes in later prompts):

**Auth Routes**:
- POST /api/v1/auth/register
- POST /api/v1/auth/login
- POST /api/v1/auth/refresh
- POST /api/v1/auth/logout

**User Routes**:
- GET /api/v1/users/me
- PATCH /api/v1/users/me
- DELETE /api/v1/users/me

**Portfolio Routes**:
- GET /api/v1/portfolios
- POST /api/v1/portfolios
- GET /api/v1/portfolios/:id
- PATCH /api/v1/portfolios/:id
- DELETE /api/v1/portfolios/:id

**Import Routes** (stubs only):
- POST /api/v1/imports/csv
- POST /api/v1/imports/exchange/connect
- GET /api/v1/imports/status/:jobId

**Transaction Routes** (stubs only):
- GET /api/v1/portfolios/:id/transactions
- POST /api/v1/portfolios/:id/transactions
- DELETE /api/v1/transactions/:id

**Tax Routes** (stubs only):
- POST /api/v1/tax/calculate
- GET /api/v1/tax/reports
- GET /api/v1/tax/reports/:id
</api_endpoints>

<output>
Create the following files with fully implemented code:

- `./package.json` - Complete dependency list
- `./tsconfig.json` - TypeScript configuration
- `./backend/src/main.ts` - Application entry point
- `./backend/src/database/schema.prisma` or equivalent ORM schema
- `./backend/src/database/migrations/001_initial_schema.sql` - Initial database schema
- `./backend/src/common/config/index.ts` - Configuration management
- `./backend/src/common/middleware/` - All middleware files (auth, error, logging, validation)
- `./backend/src/modules/auth/` - Complete auth module (routes, controllers, services, DTOs)
- `./backend/src/modules/users/` - Complete user module
- `./backend/src/modules/portfolios/` - Complete portfolio module
- `./backend/src/modules/imports/` - Import module with stub endpoints
- `./backend/src/modules/transactions/` - Transaction module with stub endpoints
- `./backend/src/modules/tax/` - Tax module with stub endpoints
- `./.env.example` - Example environment variables
- `./README.md` - Setup instructions and architecture overview
- `./docker-compose.yml` - PostgreSQL, Redis, and backend service configuration

Go beyond the basics: Include comprehensive error handling, input validation on all endpoints, rate limiting configuration, request ID tracking, health check endpoints, and database connection pooling. Add thoughtful comments explaining architectural decisions.
</output>

<verification>
Before declaring complete, verify:

1. **Database Schema**: Run the migration and verify all tables are created with proper relationships
2. **API Testing**: Test all implemented endpoints (auth, users, portfolios) with curl or Postman
3. **Authentication Flow**: Verify JWT generation, validation, and refresh token mechanism works
4. **Environment Setup**: Ensure the application starts successfully with docker-compose
5. **Type Safety**: Run TypeScript compiler and ensure no errors
6. **Validation**: Test that input validation catches invalid requests
7. **Error Handling**: Trigger errors intentionally and verify proper error responses

Run these commands to validate:
```bash
npm install
npm run build
docker-compose up -d
npm run migrate
npm run test
npm run start:dev
```

Test authentication endpoint:
```bash
curl -X POST http://localhost:3000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"Test123456!"}'
```
</verification>

<success_criteria>
- ✅ Complete backend project structure created with TypeScript
- ✅ PostgreSQL schema designed and migration files created
- ✅ Redis and Bull queue configured for background jobs
- ✅ Authentication system fully implemented with JWT
- ✅ User and portfolio modules complete with CRUD operations
- ✅ Stub endpoints created for imports, transactions, and tax modules
- ✅ Comprehensive middleware (auth, error handling, validation, logging)
- ✅ Docker Compose setup for local development
- ✅ All implemented endpoints tested and working
- ✅ TypeScript compiles without errors
- ✅ Documentation explains architecture and setup process
</success_criteria>