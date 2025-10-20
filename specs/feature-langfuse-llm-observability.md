# Feature: Langfuse LLM Observability Integration

## Feature Description
Implement comprehensive LLM observability using Langfuse to track, monitor, and analyze all Claude API calls made by the Catalyst Newsletter Generator application. This feature will provide visibility into token usage, request latency, error rates, prompt effectiveness, and cost tracking across newsletter generation and refinement operations. The integration will enable data-driven optimization of prompts, identification of performance bottlenecks, and better resource management.

## User Story
As a product manager and developer
I want to track all LLM API calls with detailed metrics and traces
So that I can monitor costs, optimize prompts, debug issues, and improve the overall performance of the newsletter generation system

## Problem Statement
Currently, the Catalyst Newsletter Generator application makes multiple Claude API calls (newsletter generation, streaming generation, and refinement) without any centralized observability. This creates several challenges:
- No visibility into cumulative token usage and associated costs
- Difficult to debug API failures or performance issues
- No data to optimize prompts or model selection
- Cannot correlate generation quality with prompt variations
- Missing insights into user behavior and system performance patterns
- No alerting mechanism for API rate limits or cost thresholds

## Solution Statement
Integrate Langfuse SDK into the application's Claude API client layer to automatically capture and log all LLM interactions. Langfuse will provide:
- Automatic tracing of all Claude API calls with full request/response capture
- Real-time token usage and cost tracking with project-level aggregation
- Error tracking with context for debugging API failures
- Prompt versioning and A/B testing capabilities
- Performance metrics (latency, throughput) for optimization
- Dashboard for visualization and analysis
- Integration with existing error handling and logging infrastructure

## Relevant Files
Use these files to implement the feature:

- **lib/claude-api.ts** (lines 1-200) - Core Claude API integration functions
  - Contains `generateNewsletterWithClaude()` for non-streaming generation
  - Contains `streamNewsletterGeneration()` for streaming generation
  - Implements error handling with `ClaudeAPIError` class
  - All LLM calls originate from this file - primary integration point

- **app/api/generate/stream/route.ts** (lines 1-411) - Streaming newsletter generation endpoint
  - Calls `streamNewsletterGeneration()` for real-time content generation (line 265)
  - Handles generation lifecycle from pending → processing → completed/failed
  - Creates Newsletter and NewsletterGeneration database records
  - Requires tracing context for associating generation requests with traces

- **app/api/generate/route.ts** (lines 1-120) - Non-streaming generation endpoint
  - Orchestrates generation request creation
  - Generates agent prompts via `generateAgentPrompt()`
  - Stores configuration in NewsletterGeneration model
  - Entry point for generation tracing

- **app/api/refine/route.ts** (lines 1-76) - Newsletter refinement endpoint
  - Currently uses mock refinement (needs real Claude integration)
  - Will need tracing for refinement operations
  - Should track refinement iterations and prompt variations

### New Files

- **lib/observability/langfuse.ts** - Langfuse client wrapper and utilities
  - Initialize and export Langfuse singleton client
  - Provide wrapper functions for traced Claude calls
  - Handle trace lifecycle management (start, update, finalize)
  - Implement error handling and fallback behavior

- **lib/observability/types.ts** - TypeScript type definitions for observability
  - Define trace metadata interfaces
  - Generation context types
  - Metric aggregation types

- **lib/observability/middleware.ts** - Optional request-level tracing middleware
  - Extract user/session context from requests
  - Create parent traces for API requests
  - Attach trace IDs to responses for debugging

## Implementation Plan

### Phase 1: Foundation
Set up Langfuse infrastructure and create the core observability layer:
1. Install Langfuse SDK (`langfuse` npm package)
2. Add Langfuse configuration to environment variables (.env.sample)
3. Create Langfuse client singleton with proper initialization and error handling
4. Design trace hierarchy: Request → Generation → LLM Calls
5. Implement wrapper utilities for traced LLM calls with automatic metadata capture

### Phase 2: Core Implementation
Integrate Langfuse tracing into all Claude API call paths:
1. Wrap `generateNewsletterWithClaude()` with Langfuse generation tracking
2. Wrap `streamNewsletterGeneration()` with streaming-aware trace capturing
3. Add metadata enrichment (model, temperature, max_tokens, user context)
4. Implement error capture and trace finalization in catch blocks
5. Add token usage and cost tracking from API responses
6. Create utility functions for consistent trace naming and tagging

### Phase 3: Integration
Connect Langfuse tracing to API routes and enable advanced features:
1. Add trace context to newsletter generation endpoints (stream and non-stream)
2. Implement generation-level metadata (sources count, date range, format)
3. Add user/session context to traces for multi-tenant tracking
4. Create database record association (trace ID → NewsletterGeneration ID)
5. Implement prompt versioning and tagging for A/B testing
6. Add optional request-level tracing middleware for full request lifecycle visibility

## Step by Step Tasks

### 1. Install Dependencies and Setup Environment
- Add `langfuse` package to project: `cd ../catalyst-newsletter && npm install langfuse`
- Add Langfuse environment variables to `.env.sample`:
  - `LANGFUSE_PUBLIC_KEY` - Public API key from Langfuse dashboard
  - `LANGFUSE_SECRET_KEY` - Secret API key from Langfuse dashboard
  - `LANGFUSE_HOST` - Langfuse instance URL (default: https://cloud.langfuse.com)
  - `LANGFUSE_ENABLED` - Feature flag to enable/disable (default: true)
- Document Langfuse setup in README.md under "Setup Instructions" section

### 2. Create Observability Infrastructure
- Create `lib/observability/types.ts` with TypeScript interfaces:
  - `GenerationMetadata` - newsletter generation context
  - `ClaudeTraceMetadata` - Claude API call metadata
  - `TraceContext` - parent trace references
- Create `lib/observability/langfuse.ts` with:
  - Langfuse client singleton initialization with environment variable validation
  - `getLangfuseClient()` - safe client getter with error handling
  - `isLangfuseEnabled()` - feature flag check
  - Graceful degradation when Langfuse is not configured
- Add unit tests for Langfuse client initialization and error states

### 3. Implement Claude API Tracing Wrappers
- In `lib/observability/langfuse.ts`, create wrapper utilities:
  - `withGenerationTrace()` - wrapper for non-streaming Claude calls
  - `withStreamingGenerationTrace()` - wrapper for streaming Claude calls
  - Both should capture: prompt, model, parameters, response, tokens, latency
- Implement automatic error capturing in trace metadata
- Add generation finalization with usage statistics
- Ensure wrappers are non-blocking and fail gracefully

### 4. Integrate Tracing into claude-api.ts
- Modify `generateNewsletterWithClaude()` in `lib/claude-api.ts`:
  - Wrap Anthropic API call with `withGenerationTrace()`
  - Pass metadata: model, max_tokens, temperature, operation="newsletter_generation"
  - Capture token usage from response in trace
  - Ensure existing error handling (`ClaudeAPIError`) still works
- Modify `streamNewsletterGeneration()` in `lib/claude-api.ts`:
  - Wrap streaming call with `withStreamingGenerationTrace()`
  - Accumulate token counts across stream chunks
  - Finalize trace after stream completes or errors
- Test both functions work correctly with and without Langfuse enabled

### 5. Add Trace Context to Generation Endpoints
- Modify `app/api/generate/route.ts`:
  - Create parent trace for generation request with metadata: userId, dateRange, sources count, outputFormat
  - Store trace ID in `NewsletterGeneration` model for correlation
  - Pass trace context to downstream Claude API calls
- Modify `app/api/generate/stream/route.ts`:
  - Retrieve trace context from generation record
  - Pass trace context when calling `streamNewsletterGeneration()`
  - Update trace with completion status and final metadata
  - Add trace URL to response for debugging
- Ensure trace IDs are logged for debugging correlation

### 6. Implement Refinement Endpoint Tracing
- Update `app/api/refine/route.ts` to use real Claude API instead of mock:
  - Call `generateNewsletterWithClaude()` with refinement prompt
  - Wrap with generation trace tagged as operation="refinement"
  - Include metadata: original content length, refinement prompt, section
  - Track refinement iterations and prompt variations
- Test refinement with Langfuse integration

### 7. Add Advanced Metadata and Tagging
- Enhance trace metadata capture:
  - User/session context (tenant ID, user ID if available)
  - Generation configuration (format, sections, filters)
  - Source metadata (count, importance levels, topics)
  - Model selection and parameters
- Implement consistent tagging strategy:
  - Tags: operation type, model, success/failure, tenant
  - Enable filtering and aggregation in Langfuse dashboard
- Add custom metrics: sources analyzed, content length, processing time

### 8. Implement Database Schema Updates
- Add `traceId` field to `NewsletterGeneration` model in `prisma/schema.prisma`:
  - `traceId String? @db.VarChar(255)` - Langfuse trace ID for correlation
- Create and run Prisma migration: `npm run db:migrate`
- Update generation creation logic to store trace ID
- Add database query utilities for trace lookup

### 9. Create Observability Dashboard Utilities
- Create `lib/observability/dashboard.ts` with helper functions:
  - `getGenerationTraceUrl()` - generate Langfuse dashboard URL for trace
  - `getProjectMetrics()` - aggregate metrics for current project
  - Utility functions for common queries and analytics
- Add API endpoint `/api/observability/metrics` for internal dashboards
- Document how to access Langfuse dashboard and interpret metrics

### 10. Add Error Alerting and Monitoring
- Implement trace-level error capturing with full context:
  - Capture `ClaudeAPIError` details in trace metadata
  - Include prompt, parameters, and error type
  - Add stack traces for debugging
- Set up Langfuse webhooks for critical errors (optional)
- Document alerting setup in README.md

### 11. Implement Testing Strategy
- Create unit tests in `__tests__/lib/observability/langfuse.test.ts`:
  - Test client initialization with valid/invalid config
  - Test trace creation and finalization
  - Test graceful degradation when disabled
- Create integration tests in `__tests__/api/generate-with-observability.test.ts`:
  - Test full generation flow with tracing
  - Verify trace metadata accuracy
  - Test error scenarios with trace capturing
- Add E2E test to verify traces appear in Langfuse dashboard

### 12. Documentation and Rollout
- Update README.md with Langfuse setup instructions:
  - How to create Langfuse account and project
  - How to obtain API keys
  - Configuration options and feature flags
  - Dashboard access and common queries
- Create `docs/observability.md` with:
  - Architecture overview and trace hierarchy
  - Metadata schema and tagging conventions
  - Common debugging workflows
  - Cost analysis and optimization tips
- Add troubleshooting section for Langfuse connectivity issues

### 13. Run Validation Commands
- Execute all validation commands to ensure feature works correctly with zero regressions
- Verify traces appear in Langfuse dashboard
- Check all existing functionality still works

## Testing Strategy

### Unit Tests
- **Langfuse Client Initialization**
  - Test successful initialization with valid environment variables
  - Test graceful failure with missing or invalid credentials
  - Test feature flag (LANGFUSE_ENABLED) enables/disables tracing
  - Test singleton pattern ensures single client instance

- **Trace Wrapper Functions**
  - Test `withGenerationTrace()` captures prompt, response, and metadata
  - Test `withStreamingGenerationTrace()` accumulates streaming data
  - Test error scenarios are captured in trace metadata
  - Test wrappers don't throw when Langfuse is disabled

- **Metadata Construction**
  - Test generation metadata extraction from config objects
  - Test Claude API metadata extraction (tokens, model, latency)
  - Test error metadata capture from ClaudeAPIError

### Integration Tests
- **End-to-End Generation Flow**
  - Test non-streaming generation creates trace with correct hierarchy
  - Test streaming generation creates trace and captures all chunks
  - Test trace ID is stored in NewsletterGeneration database record
  - Test refinement endpoint creates separate trace linked to parent

- **Error Handling**
  - Test Claude API errors are captured in traces with full context
  - Test application continues to function when Langfuse API is down
  - Test traces are finalized even when errors occur
  - Test error traces include prompt and parameters for debugging

- **Metadata Accuracy**
  - Test all expected metadata fields are present in traces
  - Test token usage calculations match API responses
  - Test cost calculations are accurate
  - Test trace timestamps and latency measurements

### Edge Cases
- Langfuse API is unreachable or times out - generation should continue
- Environment variables are misconfigured - fail gracefully with logging
- Streaming generation is interrupted mid-stream - finalize partial trace
- Multiple concurrent generations - traces are independent and don't interfere
- Very large prompts (>100k tokens) - trace capture doesn't exceed size limits
- Rate limiting by Langfuse - implement backoff and queuing
- Network proxy or firewall blocks Langfuse - detect and disable gracefully

## Acceptance Criteria
- [ ] All Claude API calls in `lib/claude-api.ts` are instrumented with Langfuse tracing
- [ ] Newsletter generation (streaming and non-streaming) creates traces with complete metadata
- [ ] Refinement operations create separate traces with proper parent linking
- [ ] Token usage and costs are accurately tracked for every generation
- [ ] Error traces capture full context (prompt, parameters, error details) for debugging
- [ ] Trace IDs are stored in `NewsletterGeneration` database records for correlation
- [ ] Feature can be enabled/disabled via `LANGFUSE_ENABLED` environment variable
- [ ] Application functions normally when Langfuse is disabled or unavailable
- [ ] README.md and documentation include Langfuse setup instructions
- [ ] All existing tests pass without modification
- [ ] New unit and integration tests provide >80% coverage of observability code
- [ ] Traces are visible in Langfuse dashboard with correct hierarchy and metadata
- [ ] No performance degradation in generation time (< 5% overhead)
- [ ] Zero regressions in existing newsletter generation functionality

## Validation Commands
Execute every command to validate the feature works correctly with zero regressions.

- `cd ../catalyst-newsletter && npm run build` - Build the application with Langfuse integration
- `cd ../catalyst-newsletter && npm test` - Run all existing and new tests (when test suite exists)
- `cd ../catalyst-newsletter && npm run lint` - Ensure code meets linting standards
- `cd ../catalyst-newsletter && npm run type-check` - Verify TypeScript types are correct (if script exists)
- `cd ../catalyst-newsletter && npm run dev` - Start development server and verify app loads
- Manual validation: Generate a newsletter and verify trace appears in Langfuse dashboard
- Manual validation: Trigger an API error and verify error trace is captured
- Manual validation: Test with `LANGFUSE_ENABLED=false` and verify app works without tracing
- Manual validation: Check database for `traceId` field in `NewsletterGeneration` records
- Performance test: Compare generation time before/after Langfuse integration (< 5% overhead)

## Notes

### Dependencies
- This feature requires adding the `langfuse` npm package (official Langfuse Node.js SDK)
- Langfuse SDK is maintained by Langfuse and compatible with Next.js 14/15
- No additional backend services required - uses Langfuse cloud or self-hosted instance

### Langfuse Account Setup
- Developers should create a free Langfuse account at https://cloud.langfuse.com
- Create a project for "Catalyst Newsletter Generator"
- Generate Public and Secret API keys from project settings
- Optionally self-host Langfuse for full data control: https://langfuse.com/docs/deployment/self-host

### Cost Considerations
- Langfuse cloud has a generous free tier: 50k observations/month
- Current application usage (~10-20 generations/day) well within free tier
- Observability overhead is minimal (~10ms per trace)
- Token costs from Claude API are more significant than Langfuse overhead

### Future Enhancements
- Implement prompt versioning and A/B testing using Langfuse prompt management
- Add user-facing analytics dashboard powered by Langfuse API
- Set up automated alerts for high costs or error rates
- Integrate with Slack/email for critical error notifications
- Implement cost budgets and automatic throttling
- Add dataset capturing for fine-tuning future models
- Create synthetic test cases from production traces

### Compliance and Privacy
- Prompts may contain sensitive healthcare information - review Langfuse data residency options
- Consider self-hosting Langfuse for healthcare compliance (HIPAA, GDPR)
- Implement PII filtering before sending to Langfuse if required
- Document data retention policies for traces

### Migration and Rollout
- Phase 1: Enable for internal testing only (subset of users)
- Phase 2: Monitor dashboards and validate data accuracy
- Phase 3: Enable for all users with monitoring
- Implement feature flag at code level for gradual rollout
- Keep Langfuse optional for first 2 weeks to ensure stability
