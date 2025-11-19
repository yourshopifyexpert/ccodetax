<objective>
Build a comprehensive CSV import engine that can parse transaction data from all major cryptocurrency exchanges and wallets. This system must intelligently handle different CSV formats, auto-detect exchange types, provide manual field mapping for unknown formats, and normalize all data into a consistent transaction format.

This is a critical component because accurate data import is the foundation for correct tax calculations. The system must be robust enough to handle edge cases, malformed data, and evolving exchange formats.
</objective>

<context>
You're building on the backend architecture created in prompt 001. The CSV import system needs to:
- Support 20+ major exchanges (Coinbase, Binance, Kraken, Gemini, FTX, KuCoin, Bitfinex, Bitstamp, etc.)
- Auto-detect exchange format from CSV headers and data patterns
- Provide fallback manual field mapping UI (API endpoints for frontend)
- Handle various transaction types: trades, transfers, staking rewards, mining income, airdrops, DeFi interactions
- Parse dates in multiple formats across different locales
- Handle multiple fiat currencies and crypto assets
- Validate and sanitize imported data
- Process large files (100k+ rows) efficiently using job queues
- Detect and handle duplicate imports

The import engine should also support API-based imports from exchanges (primary method), with CSV as a reliable fallback when API access isn't available or for historical data.
</context>

<requirements>
1. **Exchange Parser Library**: Create individual parser classes for each supported exchange
2. **Auto-Detection**: Analyze CSV headers and data to identify exchange format
3. **Manual Mapping**: API endpoints to support custom field mapping for unknown formats
4. **Data Normalization**: Convert all formats to unified transaction schema
5. **Validation**: Comprehensive data validation and error reporting
6. **Background Processing**: Use Bull queue from prompt 001 for async processing
7. **Progress Tracking**: Real-time progress updates for large imports
8. **Duplicate Detection**: Identify and handle duplicate transactions
9. **Error Recovery**: Partial import support with detailed error logs
10. **Testing**: Unit tests for each parser with real sample data
</requirements>

<implementation>
Thoroughly analyze different CSV formats to build a robust, extensible parser system. Consider edge cases like:
- Missing columns (some exchanges don't include fees)
- Ambiguous transaction types (is this a transfer or a trade?)
- Timezone handling (UTC vs local time)
- Decimal precision issues for crypto amounts
- Special characters in asset names

Follow these steps:

1. **Parser Architecture**:
   ```typescript
   // Base parser interface
   interface IExchangeParser {
     name: string;
     detectFormat(headers: string[], sampleRows: any[][]): boolean;
     parse(rows: any[][], mappingOverride?: FieldMapping): Transaction[];
     getSupportedFields(): Field[];
   }

   // Unified transaction format
   interface NormalizedTransaction {
     type: TransactionType;
     timestamp: Date;
     asset: string;
     amount: Decimal;
     price?: Decimal;
     fiatCurrency?: string;
     fiatValue?: Decimal;
     fee?: Decimal;
     feeAsset?: string;
     exchange: string;
     externalId?: string;
     notes?: string;
     rawData: any;
   }
   ```

2. **Exchange-Specific Parsers**:
   Create parser classes for each exchange in `backend/src/modules/imports/parsers/`:
   - `CoinbaseParser.ts`
   - `BinanceParser.ts`
   - `KrakenParser.ts`
   - `GeminiParser.ts`
   - `GenericParser.ts` (fallback with manual mapping)

   Each parser should:
   - Define expected headers (with variations)
   - Map exchange-specific transaction types to normalized types
   - Handle exchange-specific quirks (e.g., Coinbase uses "Buy" vs Binance uses "MARKET_BUY")
   - Parse timestamps correctly for that exchange
   - Extract all relevant fields including fees

3. **Auto-Detection Service**:
   ```typescript
   // Analyze CSV to determine exchange
   class ExchangeDetector {
     detect(headers: string[], sampleRows: any[][]): {
       exchange: string;
       confidence: number;
       parser: IExchangeParser;
     };
   }
   ```

   Use scoring algorithm based on:
   - Exact header matches (high weight)
   - Partial header matches (medium weight)
   - Data pattern matching (low weight)
   - Known exchange-specific identifiers

4. **CSV Processing Pipeline**:
   ```
   Upload CSV → Validate file → Detect exchange → Parse with specific parser
   → Validate transactions → Check for duplicates → Save to database
   → Update portfolio → Trigger tax recalculation (if needed)
   ```

5. **Background Job Implementation**:
   ```typescript
   // Bull job processor
   @Processor('csv-import')
   class CsvImportProcessor {
     @Process('parse-csv')
     async handleCsvImport(job: Job<CsvImportData>) {
       // Emit progress updates
       // Handle errors gracefully
       // Store results
     }
   }
   ```

6. **Duplicate Detection**:
   Check for existing transactions using:
   - External transaction ID (if provided by exchange)
   - Combination of: timestamp + asset + amount + exchange
   - Fuzzy matching for near-duplicates (within 1 second, similar amounts)

7. **Manual Mapping API**:
   For unknown CSV formats, provide endpoints:
   - `POST /api/v1/imports/csv/analyze` - Returns detected fields and preview
   - `POST /api/v1/imports/csv/map` - Accept user field mapping
   - `POST /api/v1/imports/csv/import` - Execute import with custom mapping

**Why these design decisions matter**:
- Individual parser classes make it easy to add new exchanges without breaking existing ones
- Auto-detection reduces user friction - they just upload and it works
- Background jobs prevent timeouts and allow users to continue using the app while imports run
- Duplicate detection prevents double-counting gains/losses which would cause incorrect tax calculations
- Storing raw data allows re-processing if we discover bugs in parsers later
</implementation>

<exchange_parsers>
Implement complete parsers for at least these exchanges (create more if time permits):

1. **Coinbase/Coinbase Pro**: Different formats for consumer vs pro
2. **Binance**: Handle both spot and futures CSVs
3. **Kraken**: Complex format with multiple transaction types
4. **Gemini**: Relatively simple format
5. **Generic**: Flexible parser with manual mapping

For each parser, include:
- Header detection patterns (exact and fuzzy matching)
- Transaction type mapping
- Date parsing (handle multiple formats)
- Amount and price extraction
- Fee handling
- Test data samples in `backend/src/modules/imports/parsers/__tests__/samples/`
</exchange_parsers>

<api_endpoints>
Implement these endpoints (building on stubs from prompt 001):

**POST /api/v1/imports/csv/upload**
- Accept multipart/form-data file upload
- Validate file type and size
- Store temporarily
- Return upload ID

**POST /api/v1/imports/csv/analyze**
- Analyze uploaded CSV
- Detect exchange format
- Return: detected exchange, confidence score, field preview, row count

**POST /api/v1/imports/csv/confirm**
- Start background import job
- Accept optional field mapping override
- Return job ID for progress tracking

**GET /api/v1/imports/jobs/:jobId**
- Return job status (pending/processing/completed/failed)
- Include progress percentage
- Include transaction count and any errors

**GET /api/v1/imports/history**
- List all imports for user's portfolios
- Include stats: transactions imported, duplicates found, errors

**POST /api/v1/imports/csv/map-fields**
- For unknown CSV formats
- Accept user-defined field mapping
- Save mapping for future imports
- Execute import with custom mapping
</api_endpoints>

<output>
Create/modify these files:

- `./backend/src/modules/imports/services/CsvImportService.ts` - Main import orchestration
- `./backend/src/modules/imports/services/ExchangeDetector.ts` - Auto-detection logic
- `./backend/src/modules/imports/parsers/base/IExchangeParser.ts` - Parser interface
- `./backend/src/modules/imports/parsers/CoinbaseParser.ts` - Full implementation
- `./backend/src/modules/imports/parsers/BinanceParser.ts` - Full implementation
- `./backend/src/modules/imports/parsers/KrakenParser.ts` - Full implementation
- `./backend/src/modules/imports/parsers/GeminiParser.ts` - Full implementation
- `./backend/src/modules/imports/parsers/GenericParser.ts` - Manual mapping fallback
- `./backend/src/modules/imports/processors/CsvImportProcessor.ts` - Bull queue processor
- `./backend/src/modules/imports/dto/` - DTOs for import requests/responses
- `./backend/src/modules/imports/controllers/ImportsController.ts` - API endpoints
- `./backend/src/modules/imports/__tests__/` - Comprehensive test suite with sample CSVs
- `./backend/src/modules/transactions/services/DuplicateDetectionService.ts` - Duplicate checking
- `./backend/src/modules/transactions/services/TransactionNormalizationService.ts` - Data normalization

Go beyond the basics: Include parsers for 10+ exchanges, not just the minimum. Add intelligent date parsing that handles ISO 8601, Unix timestamps, and various locale formats. Implement fuzzy duplicate detection. Create detailed error messages that help users fix issues in their CSVs. Add validation that catches common data issues (negative amounts, future dates, invalid asset symbols).
</output>

<testing_data>
Create sample CSV files for testing in `backend/src/modules/imports/parsers/__tests__/samples/`:
- `coinbase_sample.csv` - 20-30 realistic transactions
- `binance_sample.csv` - Including various transaction types
- `kraken_sample.csv` - Complex transactions
- `gemini_sample.csv` - Simple format
- `unknown_format.csv` - For testing manual mapping

Include edge cases in samples: zero amounts, missing fees, transfers, staking rewards, etc.
</testing_data>

<verification>
Before completing, thoroughly verify:

1. **Parser Accuracy**: Test each parser with sample CSVs
   - Verify all fields extracted correctly
   - Check transaction type mapping
   - Validate date parsing for different formats

2. **Auto-Detection**: Test detection with 10+ different CSVs
   - Verify correct exchange identified
   - Check confidence scores are reasonable
   - Test with ambiguous formats

3. **Background Processing**: Test with large CSV (1000+ rows)
   - Verify job completes successfully
   - Check progress updates work
   - Confirm transactions saved to database

4. **Duplicate Detection**: Import same CSV twice
   - Verify duplicates detected
   - Check that duplicate transactions aren't created

5. **Error Handling**: Test with malformed CSVs
   - Missing required columns
   - Invalid date formats
   - Non-numeric amounts
   - Verify helpful error messages

6. **Manual Mapping**: Test generic parser
   - Verify field mapping API works
   - Test custom mapping saves and applies correctly

Run test suite:
```bash
npm run test -- imports
```

Test import flow:
```bash
# Upload CSV
curl -X POST http://localhost:3000/api/v1/imports/csv/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@coinbase_sample.csv" \
  -F "portfolioId=123"

# Analyze
curl -X POST http://localhost:3000/api/v1/imports/csv/analyze \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"uploadId":"abc123"}'

# Confirm import
curl -X POST http://localhost:3000/api/v1/imports/csv/confirm \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"uploadId":"abc123","portfolioId":"123"}'
```
</verification>

<success_criteria>
- ✅ Parser interface and base classes defined
- ✅ Individual parsers implemented for 5+ major exchanges
- ✅ Auto-detection system works with 90%+ accuracy on test data
- ✅ Generic parser with manual mapping capability
- ✅ Background job processing with progress tracking
- ✅ Duplicate detection prevents re-importing same transactions
- ✅ All API endpoints implemented and tested
- ✅ Comprehensive test suite with sample CSVs
- ✅ Transaction normalization produces consistent data format
- ✅ Error handling provides actionable feedback to users
- ✅ Can successfully import and normalize 1000+ transaction CSV
- ✅ Documentation explains how to add new exchange parsers
</success_criteria>