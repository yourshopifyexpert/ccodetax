<objective>
Build a comprehensive exchange API integration system that connects directly to major cryptocurrency exchanges to automatically import transaction data. This is the primary data import method (with CSV as fallback), providing users with seamless, automatic portfolio synchronization.

This system must handle API authentication, rate limiting, pagination, real-time syncing, and normalize data from diverse API formats into the unified transaction schema.
</objective>

<context>
You're building on the backend from prompt 001 and complementing the CSV import from prompt 002. Exchange API integration is preferred over CSV because:
- Automatic updates without manual exports
- More complete data (some exchanges provide more details via API)
- Real-time or scheduled syncing
- Better user experience (connect once, sync automatically)

The system must support:
- 10+ major exchanges with REST APIs
- OAuth or API key authentication per exchange requirements
- Secure credential storage (encryption at rest)
- Scheduled background sync jobs
- Rate limit handling and retry logic
- Incremental syncing (only fetch new data since last sync)
- Error handling and user notifications
- WebSocket subscriptions for real-time updates (optional enhancement)

Exchanges to prioritize:
1. Coinbase/Coinbase Pro (OAuth + API key options)
2. Binance (API key)
3. Kraken (API key)
4. Gemini (API key)
5. KuCoin (API key)
6. Bitfinex (API key)
7. Bitstamp (API key)
8. FTX/FTX US (if still operational)
9. Crypto.com (API key)
10. Huobi (API key)
</context>

<requirements>
1. **Exchange Connectors**: Individual service classes for each exchange API
2. **Authentication**: Secure storage of API credentials (encrypted)
3. **Rate Limiting**: Respect each exchange's rate limits, implement backoff
4. **Pagination**: Handle paginated responses, fetch all historical data
5. **Incremental Sync**: Only fetch transactions since last sync
6. **Data Normalization**: Convert exchange API responses to unified transaction format
7. **Scheduled Jobs**: Automatic daily/hourly syncs via cron jobs
8. **Error Recovery**: Retry failed syncs, alert users of connection issues
9. **Webhook Support**: Receive real-time updates where available
10. **Testing**: Mock API responses for testing without real API calls
</requirements>

<implementation>
Consider the challenges of working with external APIs:
- Each exchange has different authentication (OAuth, HMAC signatures, etc.)
- Rate limits vary (some allow 10 req/sec, others 1 req/sec)
- API responses have different structures
- Some APIs are paginated by page number, others by cursor/timestamp
- Network failures and timeouts must be handled gracefully
- API keys must be stored securely and never logged
- Users need visibility into sync status and any issues

Follow these steps:

1. **Exchange Connector Architecture**:
   ```typescript
   interface IExchangeConnector {
     name: string;

     // Authentication
     authenticate(credentials: ExchangeCredentials): Promise<boolean>;
     refreshAuth?(): Promise<void>; // For OAuth

     // Data fetching
     fetchTransactions(since?: Date): Promise<ExchangeTransaction[]>;
     fetchBalances(): Promise<AssetBalance[]>;
     fetchTrades(since?: Date): Promise<Trade[]>;
     fetchDeposits(since?: Date): Promise<Deposit[]>;
     fetchWithdrawals(since?: Date): Promise<Withdrawal[]>;

     // Metadata
     getRateLimits(): RateLimitConfig;
     supportsWebhooks(): boolean;
     supportsIncremental(): boolean;
   }

   abstract class BaseExchangeConnector implements IExchangeConnector {
     protected httpClient: AxiosInstance;
     protected rateLimiter: RateLimiter;

     protected async makeRequest<T>(config: RequestConfig): Promise<T> {
       // Automatic rate limiting
       // Retry logic
       // Error handling
     }
   }
   ```

2. **Exchange-Specific Connectors**:
   Create connector classes in `backend/src/modules/exchanges/connectors/`:

   **Coinbase Connector** (`CoinbaseConnector.ts`):
   - Supports OAuth 2.0 flow
   - REST API v2
   - Pagination via 'starting_after' cursor
   - Rate limit: 10,000 requests/hour

   **Binance Connector** (`BinanceConnector.ts`):
   - HMAC SHA256 signature authentication
   - Weight-based rate limiting
   - Pagination via fromId/limit
   - Separate endpoints for spot, margin, futures

   **Kraken Connector** (`KrakenConnector.ts`):
   - API key + private key signature
   - Tiered rate limits (counter-based)
   - Pagination via offset
   - Specific endpoints for ledger, trades, deposits, withdrawals

   **Gemini Connector** (`GeminiConnector.ts`):
   - API key with payload signature
   - Simple rate limits (120 req/min public, 600 req/min private)
   - Pagination via timestamp + limit

3. **Credential Management**:
   ```typescript
   class ExchangeCredentialService {
     // Encrypt API keys before storing
     async saveCredentials(
       userId: string,
       exchange: string,
       credentials: ExchangeCredentials
     ): Promise<void> {
       const encrypted = this.encrypt(credentials);
       await this.db.exchangeCredentials.create({
         userId,
         exchange,
         credentials: encrypted,
       });
     }

     async getCredentials(
       userId: string,
       exchange: string
     ): Promise<ExchangeCredentials> {
       const record = await this.db.exchangeCredentials.findOne({
         userId,
         exchange,
       });
       return this.decrypt(record.credentials);
     }

     private encrypt(data: any): string {
       // Use AES-256-GCM with user-specific key
     }

     private decrypt(encrypted: string): any {
       // Decrypt with user-specific key
     }
   }
   ```

4. **Sync Orchestration**:
   ```typescript
   class ExchangeSyncService {
     async syncExchange(
       userId: string,
       exchangeConnectionId: string
     ): Promise<SyncResult> {
       // 1. Get connection config and credentials
       const connection = await this.getConnection(exchangeConnectionId);
       const credentials = await this.credentialService.getCredentials(
         userId,
         connection.exchange
       );

       // 2. Initialize connector
       const connector = this.getConnector(connection.exchange);
       await connector.authenticate(credentials);

       // 3. Determine sync scope (full or incremental)
       const since = connection.lastSyncedAt;

       // 4. Fetch data from exchange
       const [trades, deposits, withdrawals] = await Promise.all([
         connector.fetchTrades(since),
         connector.fetchDeposits(since),
         connector.fetchWithdrawals(since),
       ]);

       // 5. Normalize data
       const transactions = this.normalizeTransactions(
         trades,
         deposits,
         withdrawals
       );

       // 6. Save to database (check for duplicates)
       await this.saveTransactions(connection.portfolioId, transactions);

       // 7. Update connection metadata
       await this.updateConnection(exchangeConnectionId, {
         lastSyncedAt: new Date(),
         lastSyncStatus: 'success',
         transactionCount: transactions.length,
       });

       return { success: true, transactionsImported: transactions.length };
     }

     async syncAll(userId: string): Promise<SyncResult[]> {
       const connections = await this.getUserConnections(userId);
       return Promise.all(
         connections.map(conn => this.syncExchange(userId, conn.id))
       );
     }
   }
   ```

5. **Rate Limiting**:
   ```typescript
   class RateLimiter {
     private tokens: number;
     private maxTokens: number;
     private refillRate: number; // tokens per second

     async waitForToken(): Promise<void> {
       while (this.tokens < 1) {
         await this.sleep(100);
         this.refill();
       }
       this.tokens -= 1;
     }

     private refill(): void {
       const now = Date.now();
       const timePassed = (now - this.lastRefill) / 1000;
       const tokensToAdd = timePassed * this.refillRate;
       this.tokens = Math.min(this.maxTokens, this.tokens + tokensToAdd);
       this.lastRefill = now;
     }
   }
   ```

6. **Scheduled Sync Jobs**:
   ```typescript
   @Processor('exchange-sync')
   class ExchangeSyncProcessor {
     @Process('sync-exchange')
     async handleSync(job: Job<ExchangeSyncData>) {
       const { userId, exchangeConnectionId } = job.data;

       try {
         const result = await this.syncService.syncExchange(
           userId,
           exchangeConnectionId
         );

         // Notify user if significant activity detected
         if (result.transactionsImported > 0) {
           await this.notificationService.send(userId, {
             type: 'sync_complete',
             message: `Imported ${result.transactionsImported} new transactions`,
           });
         }

         return result;
       } catch (error) {
         // Log error, update connection status
         await this.handleSyncError(exchangeConnectionId, error);
         throw error; // For Bull retry mechanism
       }
     }

     @Cron('0 */6 * * *') // Every 6 hours
     async scheduledSync() {
       // Get all active connections
       const connections = await this.getActiveConnections();

       // Queue sync job for each
       for (const conn of connections) {
         await this.syncQueue.add('sync-exchange', {
           userId: conn.userId,
           exchangeConnectionId: conn.id,
         });
       }
     }
   }
   ```

7. **OAuth Flow** (for Coinbase, etc.):
   ```typescript
   class OAuthService {
     async initiateOAuth(
       userId: string,
       exchange: string
     ): Promise<{ authUrl: string; state: string }> {
       const state = generateRandomState();
       await this.saveOAuthState(userId, exchange, state);

       const authUrl = this.buildAuthUrl(exchange, state);
       return { authUrl, state };
     }

     async handleCallback(
       code: string,
       state: string
     ): Promise<ExchangeConnection> {
       // Verify state
       const { userId, exchange } = await this.validateState(state);

       // Exchange code for access token
       const tokens = await this.exchangeCodeForTokens(exchange, code);

       // Save credentials
       await this.credentialService.saveCredentials(userId, exchange, {
         accessToken: tokens.access_token,
         refreshToken: tokens.refresh_token,
         expiresAt: Date.now() + tokens.expires_in * 1000,
       });

       // Create exchange connection
       return this.createConnection(userId, exchange);
     }
   }
   ```

**Why these design decisions matter**:
- Individual connectors isolate exchange-specific logic, making it easy to add/update exchanges independently
- Rate limiting prevents getting banned from exchange APIs
- Encrypted credential storage is essential for security compliance
- Incremental syncing reduces API calls and speeds up updates
- Background jobs with retry logic ensure syncing continues even if exchanges have temporary issues
- OAuth support provides better security than asking users for API keys (when available)
</implementation>

<api_endpoints>
Implement these endpoints:

**POST /api/v1/exchanges/connect**
- Body: `{ exchange, credentials }` or `{ exchange, authMethod: 'oauth' }`
- For API key: validate and save credentials
- For OAuth: return authorization URL
- Return connection ID

**GET /api/v1/exchanges/oauth/callback**
- Query params: `code`, `state`
- Complete OAuth flow
- Return connection success

**GET /api/v1/exchanges/connections**
- List user's exchange connections
- Include: exchange name, last sync time, status, transaction count

**DELETE /api/v1/exchanges/connections/:id**
- Disconnect exchange
- Delete credentials and connection

**POST /api/v1/exchanges/connections/:id/sync**
- Manually trigger sync
- Return job ID for progress tracking

**GET /api/v1/exchanges/connections/:id/status**
- Connection health status
- Last sync time, next scheduled sync, error messages

**GET /api/v1/exchanges/sync-history/:connectionId**
- Sync history log
- Show each sync: timestamp, transactions imported, errors

**GET /api/v1/exchanges/supported**
- List supported exchanges
- Include: name, auth method, features, rate limits

**POST /api/v1/exchanges/test-credentials**
- Test credentials without saving
- Return validation result
</api_endpoints>

<output>
Create/modify these files:

- `./backend/src/modules/exchanges/interfaces/IExchangeConnector.ts` - Connector interface
- `./backend/src/modules/exchanges/connectors/BaseExchangeConnector.ts` - Base class with common logic
- `./backend/src/modules/exchanges/connectors/CoinbaseConnector.ts` - Full Coinbase implementation
- `./backend/src/modules/exchanges/connectors/BinanceConnector.ts` - Full Binance implementation
- `./backend/src/modules/exchanges/connectors/KrakenConnector.ts` - Full Kraken implementation
- `./backend/src/modules/exchanges/connectors/GeminiConnector.ts` - Full Gemini implementation
- `./backend/src/modules/exchanges/connectors/KuCoinConnector.ts` - Full KuCoin implementation
- `./backend/src/modules/exchanges/services/ExchangeSyncService.ts` - Sync orchestration
- `./backend/src/modules/exchanges/services/ExchangeCredentialService.ts` - Credential management
- `./backend/src/modules/exchanges/services/OAuthService.ts` - OAuth flow handling
- `./backend/src/modules/exchanges/services/RateLimiter.ts` - Rate limiting utility
- `./backend/src/modules/exchanges/processors/ExchangeSyncProcessor.ts` - Background sync jobs
- `./backend/src/modules/exchanges/controllers/ExchangesController.ts` - API endpoints
- `./backend/src/modules/exchanges/dto/` - DTOs for API requests/responses
- `./backend/src/modules/exchanges/__tests__/` - Test suite with mocked API responses
- `./backend/src/modules/exchanges/config/exchange-configs.ts` - Configuration for each exchange (API URLs, rate limits, etc.)

Go beyond the basics: Implement 10+ exchange connectors, not just the minimum. Add intelligent retry logic with exponential backoff. Implement connection health monitoring that detects when API keys expire or are revoked. Add webhook support for exchanges that offer it (Coinbase, Binance). Create detailed sync logs that help debug issues. Handle edge cases like exchange maintenance windows.
</output>

<testing_strategy>
Create comprehensive tests without hitting real APIs:

**Mock API Responses**:
In `backend/src/modules/exchanges/__tests__/mocks/`:
- `coinbase-responses.json` - Sample API responses from Coinbase
- `binance-responses.json` - Sample Binance responses
- `kraken-responses.json` - Sample Kraken responses
- etc.

**Unit Tests**:
```typescript
describe('BinanceConnector', () => {
  it('correctly authenticates with API key', async () => {
    const connector = new BinanceConnector();
    // Mock API calls
    const result = await connector.authenticate(credentials);
    expect(result).toBe(true);
  });

  it('handles rate limiting', async () => {
    // Mock rate limit exceeded response
    // Verify connector waits and retries
  });

  it('normalizes transactions correctly', async () => {
    const rawData = mockBinanceTransactions;
    const normalized = connector.normalizeTransactions(rawData);
    // Verify format matches our schema
  });
});
```

**Integration Tests**:
```typescript
describe('Exchange Sync Flow', () => {
  it('completes full sync for new connection', async () => {
    // Create mock connection
    // Trigger sync
    // Verify transactions saved to database
    // Verify connection metadata updated
  });

  it('handles incremental sync correctly', async () => {
    // Sync once
    // Add new mock transactions
    // Sync again
    // Verify only new transactions imported
  });
});
```
</testing_strategy>

<verification>
Before completing, verify:

1. **Authentication**: Test each connector authenticates correctly
   - API key-based exchanges
   - OAuth exchanges (Coinbase)
   - Verify credentials encrypted in database

2. **Data Fetching**: Test fetching from each exchange
   - Use mock API responses
   - Verify pagination handling
   - Test incremental sync (since last sync)

3. **Rate Limiting**: Verify rate limiter works
   - Mock rapid requests
   - Ensure requests throttled appropriately
   - Test backoff on rate limit errors

4. **Normalization**: Test data normalization
   - Compare exchange API response to normalized transaction
   - Verify all fields mapped correctly
   - Test edge cases (missing fees, unknown transaction types)

5. **Sync Jobs**: Test background sync
   - Trigger manual sync
   - Verify scheduled sync runs
   - Test error handling and retries

6. **OAuth Flow**: Test OAuth end-to-end
   - Initiate OAuth
   - Mock callback
   - Verify tokens saved correctly

7. **Error Handling**: Test failure scenarios
   - Invalid credentials
   - Network timeout
   - Exchange API error responses
   - Verify user notified appropriately

Run tests:
```bash
npm run test -- exchanges
npm run test:integration -- exchange-sync
```

Manual testing with real exchange (sandbox if available):
```bash
# Connect exchange
curl -X POST http://localhost:3000/api/v1/exchanges/connect \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "exchange": "coinbase",
    "credentials": {
      "apiKey": "test_key",
      "apiSecret": "test_secret"
    }
  }'

# Trigger sync
curl -X POST http://localhost:3000/api/v1/exchanges/connections/{id}/sync \
  -H "Authorization: Bearer $TOKEN"

# Check status
curl http://localhost:3000/api/v1/exchanges/connections/{id}/status \
  -H "Authorization: Bearer $TOKEN"
```
</verification>

<success_criteria>
- ✅ Exchange connector interface defined
- ✅ Base connector class with common functionality (rate limiting, retry, error handling)
- ✅ Full implementation for 5+ major exchanges (Coinbase, Binance, Kraken, Gemini, KuCoin)
- ✅ Secure credential storage with encryption
- ✅ OAuth flow implemented for applicable exchanges
- ✅ Sync orchestration service with incremental sync
- ✅ Rate limiting implemented per exchange specifications
- ✅ Background sync jobs with scheduling (cron)
- ✅ Error handling with retries and user notifications
- ✅ All API endpoints implemented and tested
- ✅ Data normalization produces consistent transaction format
- ✅ Comprehensive test suite with mocked API responses
- ✅ Connection health monitoring
- ✅ Sync history and logging
- ✅ Documentation for adding new exchange connectors
</success_criteria>