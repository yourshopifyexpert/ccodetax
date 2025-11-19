<objective>
Build a sophisticated tax calculation engine that computes cryptocurrency capital gains and losses across multiple countries, supports various cost basis methods (FIFO, LIFO, HIFO, Specific Identification), handles complex scenarios (wash sales, staking income, hard forks), and optimizes calculations to maximize tax refunds for users.

This is the core value proposition of the platform. The calculations must be accurate, auditable, and handle real-world complexity. A mistake here could result in users paying incorrect taxes or facing audits.
</objective>

<context>
You're building on the backend from prompt 001 and the transaction data from prompt 002. The tax engine must:
- Support multiple tax jurisdictions (US, UK, Canada, Australia, Germany, etc.) with country-specific rules
- Implement various cost basis methods and allow users to choose or let the system optimize
- Handle different transaction types: trades, income, expenses, transfers
- Track cost basis lots with lot-matching algorithms
- Calculate short-term vs long-term capital gains (jurisdiction-dependent)
- Detect and handle wash sales (US) and equivalent rules in other countries
- Calculate income from staking, mining, airdrops, hard forks
- Handle partial disposal of assets
- Support multiple fiat currencies for cost basis
- Generate detailed calculation audit trails for tax filing

The system should intelligently analyze a user's transaction history to suggest the cost basis method that minimizes their tax liability legally.
</context>

<requirements>
1. **Multi-Country Tax Rules**: Pluggable rule system for different jurisdictions
2. **Cost Basis Methods**: FIFO (First In First Out), LIFO (Last In First Out), HIFO (Highest In First Out), Specific ID, Average Cost
3. **Lot Tracking**: Maintain detailed cost basis lots for each asset
4. **Lot Matching**: Algorithm to match disposals with acquisitions based on chosen method
5. **Capital Gains**: Calculate short-term and long-term gains per jurisdiction rules
6. **Income Calculation**: Track and calculate taxable income from crypto activities
7. **Wash Sale Detection**: Identify and adjust for wash sales (US rule)
8. **Tax Optimization**: Analyze different methods and recommend best approach
9. **Audit Trail**: Detailed calculation records for each transaction
10. **Performance**: Efficiently handle portfolios with 10,000+ transactions
</requirements>

<implementation>
Deeply consider the complexity of tax calculations. Edge cases include:
- Transferring crypto between own wallets (not a taxable event, but affects cost basis tracking)
- Spending crypto on goods/services (taxable disposal)
- Crypto-to-crypto trades (how to determine cost basis in fiat)
- Hard forks and airdrops (income at receipt, then cost basis for future disposal)
- Staking rewards (income when received, then capital gains when sold)
- Margin trading, futures, options (different rules)
- Mining income (ordinary income based on fair market value when mined)
- NFTs (may have different rules than fungible tokens)
- DeFi liquidity provision (complex: impermanent loss, fees earned, LP tokens)

Follow these steps:

1. **Tax Rule Architecture**:
   ```typescript
   interface ITaxJurisdiction {
     countryCode: string;
     taxYear: number;

     // Capital gains rules
     getCapitalGainsTaxRates(): TaxBracket[];
     isLongTermGain(holdingPeriod: Duration): boolean;
     calculateCapitalGain(disposal: Disposal, lot: CostBasisLot): CapitalGain;

     // Income rules
     getTaxableEvents(): TransactionType[];
     calculateIncome(transaction: Transaction): Income;

     // Special rules
     hasWashSaleRule(): boolean;
     getWashSalePeriod(): Duration;
     allowsSpecificIdMethod(): boolean;
   }

   // Implement for each country
   class USTaxRules implements ITaxJurisdiction { }
   class UKTaxRules implements ITaxJurisdiction { }
   class CanadaTaxRules implements ITaxJurisdiction { }
   // etc.
   ```

2. **Cost Basis Lot Tracking**:
   ```typescript
   interface CostBasisLot {
     id: string;
     asset: string;
     quantity: Decimal;
     costBasis: Decimal; // in fiat
     acquisitionDate: Date;
     acquisitionType: 'purchase' | 'income' | 'fork' | 'airdrop';
     disposed: Decimal; // how much has been sold/spent
     remaining: Decimal;
   }

   class LotTracker {
     addAcquisition(transaction: Transaction): CostBasisLot;
     getAvailableLots(asset: string, asOf: Date): CostBasisLot[];
     disposeLots(asset: string, amount: Decimal, method: CostBasisMethod): LotDisposal[];
   }
   ```

3. **Lot Matching Algorithms**:
   Implement each method in `backend/src/modules/tax/services/lot-matching/`:
   - `FIFOMatcher.ts` - First in, first out
   - `LIFOMatcher.ts` - Last in, first out (stack)
   - `HIFOMatcher.ts` - Highest cost first (minimize gains)
   - `SpecificIdMatcher.ts` - User specifies which lots
   - `AverageCostMatcher.ts` - Average cost (some jurisdictions)

4. **Tax Calculator Service**:
   ```typescript
   class TaxCalculationService {
     async calculateTaxes(
       portfolioId: string,
       taxYear: number,
       countryCode: string,
       method: CostBasisMethod
     ): Promise<TaxReport> {
       // 1. Get all transactions for tax year (and prior for cost basis)
       // 2. Initialize lot tracker
       // 3. Process transactions chronologically
       // 4. Track capital gains and income
       // 5. Apply special rules (wash sales, etc.)
       // 6. Generate report
     }

     private processTransaction(
       tx: Transaction,
       lotTracker: LotTracker,
       rules: ITaxJurisdiction
     ): TaxEvent[] { }

     private detectWashSales(
       disposals: Disposal[],
       acquisitions: Transaction[],
       rules: ITaxJurisdiction
     ): WashSale[] { }
   }
   ```

5. **Tax Optimization Engine**:
   ```typescript
   class TaxOptimizationService {
     async findBestMethod(
       portfolioId: string,
       taxYear: number,
       countryCode: string
     ): Promise<OptimizationResult> {
       // Calculate taxes using each allowed method
       const results = await Promise.all([
         this.calculateWithMethod('FIFO'),
         this.calculateWithMethod('LIFO'),
         this.calculateWithMethod('HIFO'),
       ]);

       // Compare total tax liability
       // Return method with lowest liability
       // Provide detailed comparison
     }

     // More advanced: suggest specific lot selections for specific ID
     async suggestLotSelections(disposal: Transaction): Promise<LotSuggestion[]> { }
   }
   ```

6. **Country-Specific Implementation**:

   **United States** (`USTaxRules.ts`):
   - Short-term: < 1 year, taxed as ordinary income
   - Long-term: ≥ 1 year, preferential rates (0%, 15%, 20%)
   - Wash sale rule: 30 days before/after
   - Specific ID allowed with adequate records
   - Staking/mining: ordinary income at receipt

   **United Kingdom** (`UKTaxRules.ts`):
   - Same-day rule: acquisitions same day as disposal
   - Bed and breakfast rule: 30 day rule for repurchases
   - Capital gains allowance (annual exempt amount)
   - Section 104 holding (pooled cost basis)

   **Canada** (`CanadaTaxRules.ts`):
   - 50% capital gains inclusion rate
   - Superficial loss rule (30 days)
   - ACB (Adjusted Cost Base) - average cost method

   **Germany** (`GermanyTaxRules.ts`):
   - FIFO required
   - 1 year holding period for tax-free gains
   - Private sales exemption limit

7. **Calculation Audit Trail**:
   Store detailed calculation steps:
   ```typescript
   interface TaxCalculationAudit {
     transactionId: string;
     eventType: 'acquisition' | 'disposal' | 'income';
     lotsAffected: {
       lotId: string;
       quantityUsed: Decimal;
       costBasis: Decimal;
     }[];
     gain_loss?: Decimal;
     holding_period?: Duration;
     term?: 'short' | 'long';
     washedSale?: boolean;
     calculation: string; // human-readable explanation
   }
   ```

**Why these design decisions matter**:
- Pluggable jurisdiction system allows easily adding new countries without modifying core engine
- Detailed lot tracking ensures accurate FIFO/LIFO/HIFO calculations even with complex transaction histories
- Audit trails are essential if users get audited - they need to show how every number was calculated
- Tax optimization can save users thousands of dollars, making it a key differentiator
- Performance optimization matters because recalculating taxes on 10k+ transactions shouldn't take minutes
</implementation>

<api_endpoints>
Implement these endpoints (building on stubs from prompt 001):

**POST /api/v1/tax/calculate**
- Body: `{ portfolioId, taxYear, countryCode, method }`
- Trigger background calculation job
- Return job ID

**GET /api/v1/tax/calculate/:jobId**
- Return calculation status and progress
- When complete, return summary results

**POST /api/v1/tax/optimize**
- Body: `{ portfolioId, taxYear, countryCode }`
- Calculate using all methods
- Return comparison and recommendation

**GET /api/v1/tax/reports**
- List all tax reports for user
- Filter by year, country, portfolio

**GET /api/v1/tax/reports/:id**
- Detailed tax report
- Includes: total gains/losses, breakdown by asset, term (short/long), income summary

**GET /api/v1/tax/reports/:id/audit**
- Detailed audit trail
- Show calculation for each transaction
- Lot-by-lot breakdown

**GET /api/v1/tax/reports/:id/export**
- Export in various formats
- Support: CSV, PDF, TurboTax format, TaxAct format, etc.
- Generate IRS Form 8949 and Schedule D (US)
- Generate equivalent forms for other countries

**GET /api/v1/tax/methods**
- List allowed cost basis methods for a country
- Include descriptions and when to use each

**POST /api/v1/tax/reports/:id/lots/select**
- For specific ID method
- Allow user to manually select which lots to use for disposal
- Recalculate with selected lots
</api_endpoints>

<output>
Create/modify these files:

- `./backend/src/modules/tax/interfaces/ITaxJurisdiction.ts` - Tax rule interface
- `./backend/src/modules/tax/jurisdictions/USTaxRules.ts` - Complete US implementation
- `./backend/src/modules/tax/jurisdictions/UKTaxRules.ts` - Complete UK implementation
- `./backend/src/modules/tax/jurisdictions/CanadaTaxRules.ts` - Complete Canada implementation
- `./backend/src/modules/tax/jurisdictions/GermanyTaxRules.ts` - Complete Germany implementation
- `./backend/src/modules/tax/jurisdictions/AustraliaTaxRules.ts` - Complete Australia implementation
- `./backend/src/modules/tax/jurisdictions/index.ts` - Registry to get rules by country
- `./backend/src/modules/tax/services/LotTracker.ts` - Cost basis lot management
- `./backend/src/modules/tax/services/lot-matching/FIFOMatcher.ts` - Full implementation
- `./backend/src/modules/tax/services/lot-matching/LIFOMatcher.ts` - Full implementation
- `./backend/src/modules/tax/services/lot-matching/HIFOMatcher.ts` - Full implementation
- `./backend/src/modules/tax/services/lot-matching/SpecificIdMatcher.ts` - Full implementation
- `./backend/src/modules/tax/services/TaxCalculationService.ts` - Main calculation logic
- `./backend/src/modules/tax/services/TaxOptimizationService.ts` - Optimization logic
- `./backend/src/modules/tax/services/WashSaleDetectionService.ts` - Wash sale detection
- `./backend/src/modules/tax/processors/TaxCalculationProcessor.ts` - Bull queue processor
- `./backend/src/modules/tax/controllers/TaxController.ts` - API endpoints
- `./backend/src/modules/tax/dto/` - DTOs for tax calculation requests/responses
- `./backend/src/modules/tax/__tests__/` - Comprehensive test suite with edge cases
- `./backend/src/modules/reports/services/TaxReportGenerator.ts` - Generate formatted reports
- `./backend/src/modules/reports/services/Form8949Generator.ts` - US Form 8949 generation
- `./backend/src/modules/reports/services/TaxReportExporter.ts` - Export to various formats

Go beyond the basics: Implement all 5+ countries with full rule sets, not just stubs. Add intelligent optimization that considers not just total tax but also factors like certainty of recordkeeping. Create detailed, human-readable calculation explanations. Implement advanced scenarios like cross-asset wash sales. Add performance optimizations like caching intermediate calculations. Include calculation verification tests with known-correct results.
</output>

<testing_strategy>
Create comprehensive test cases in `backend/src/modules/tax/__tests__/`:

**Unit Tests**:
- Test each lot matching algorithm with known inputs/outputs
- Test each jurisdiction's rules independently
- Test wash sale detection with edge cases
- Test optimization comparison logic

**Integration Tests**:
- Full calculation flows with sample portfolios
- Multi-year calculations with carry-forward losses
- Complex scenarios: DeFi, staking, mining combinations

**Test Data**:
Create `test-portfolios/` with sample transaction sets:
- `simple-trades.json` - Basic buy/sell scenario
- `wash-sale-example.json` - Triggering wash sale rule
- `multi-year-gains.json` - Long-term vs short-term
- `staking-income.json` - Income + capital gains
- `complex-trader.json` - 1000+ transactions, multiple assets

**Validation Against Known Results**:
For critical test cases, manually calculate expected results and verify the engine matches:
```typescript
describe('US Tax Calculation', () => {
  it('correctly calculates capital gains for simple scenario', () => {
    // Buy 1 BTC at $10,000 on Jan 1, 2023
    // Sell 1 BTC at $15,000 on July 1, 2023
    // Expected: $5,000 short-term capital gain
    const result = calculateTaxes(scenario);
    expect(result.shortTermGains).toBe(5000);
    expect(result.longTermGains).toBe(0);
  });
});
```
</testing_strategy>

<verification>
Before completing, thoroughly verify:

1. **Lot Matching Accuracy**:
   - Create scenario with multiple acquisitions and disposals
   - Manually trace FIFO, LIFO, HIFO
   - Verify engine produces identical results

2. **Multi-Country Rules**:
   - Test same transactions with different country rules
   - Verify holding periods calculated correctly
   - Check country-specific special rules apply

3. **Wash Sale Detection**:
   - Create transaction sequence that triggers wash sale
   - Verify detection and cost basis adjustment
   - Test edge cases (30th day, multiple wash sales)

4. **Optimization**:
   - Run optimization on test portfolio
   - Verify recommended method actually produces lowest liability
   - Check that optimization considers all allowed methods

5. **Performance**:
   - Test with 10,000 transaction portfolio
   - Measure calculation time (should be < 10 seconds)
   - Verify memory usage is reasonable

6. **Audit Trail**:
   - Review audit trail for complex calculation
   - Verify every gain/loss can be traced to specific lots
   - Check explanations are accurate and complete

Run test suite:
```bash
npm run test -- tax
npm run test:integration -- tax-calculation
```

Test calculation:
```bash
# Trigger calculation
curl -X POST http://localhost:3000/api/v1/tax/calculate \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "portfolioId": "123",
    "taxYear": 2023,
    "countryCode": "US",
    "method": "HIFO"
  }'

# Get results
curl http://localhost:3000/api/v1/tax/reports/{reportId} \
  -H "Authorization: Bearer $TOKEN"
```

Verify optimization:
```bash
curl -X POST http://localhost:3000/api/v1/tax/optimize \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "portfolioId": "123",
    "taxYear": 2023,
    "countryCode": "US"
  }'
```
</verification>

<success_criteria>
- ✅ Tax jurisdiction interface defined
- ✅ Full implementation for 5+ countries (US, UK, Canada, Germany, Australia)
- ✅ All cost basis methods implemented and tested (FIFO, LIFO, HIFO, Specific ID, Average)
- ✅ Lot tracking system accurately maintains cost basis lots
- ✅ Lot matching algorithms produce correct results
- ✅ Capital gains calculated correctly (short-term vs long-term)
- ✅ Income from staking, mining, airdrops calculated correctly
- ✅ Wash sale detection implemented for applicable jurisdictions
- ✅ Tax optimization compares methods and recommends best approach
- ✅ Detailed audit trail generated for all calculations
- ✅ All API endpoints implemented and tested
- ✅ Can handle 10,000+ transaction portfolios efficiently
- ✅ Comprehensive test suite with known-correct validation
- ✅ Report generation in multiple formats (CSV, PDF, tax software formats)
- ✅ Documentation explains tax rules and calculation methodology
</success_criteria>