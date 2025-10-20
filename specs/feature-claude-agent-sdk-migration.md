# Feature: Claude Agent SDK Migration for Newsletter Generation

## Feature Description
Migrate the newsletter generation system from the current flat Claude API calls (@anthropic-ai/sdk) to the Claude Agent SDK (@anthropic-ai/claude-agent-sdk). The Agent SDK provides a more robust agent harness with built-in tools (WebFetch, WebSearch, Bash, Read, Write, etc.), automatic context management, and an agent loop architecture (Gather Context → Take Action → Verify Work). This migration will enable the newsletter generation agent to autonomously fetch content from sources, analyze information, and produce higher-quality newsletters without requiring custom tool implementations.

## User Story
As a newsletter administrator
I want the AI agent to autonomously research and gather content from configured news sources
So that the generated newsletters contain real, up-to-date information rather than mock content based solely on the prompt

## Problem Statement
The current implementation uses flat Claude API calls with a single prompt containing source URLs and date ranges. The AI cannot actually fetch content from URLs or interact with external resources—it can only generate newsletters based on the prompt text. This results in:
- Mock/hallucinated content rather than real news
- No actual web scraping or content retrieval from configured sources
- Limited context gathering capabilities
- Manual error handling and retry logic
- No structured agent loop for verification or iteration

## Solution Statement
Migrate to the Claude Agent SDK's `query()` function with built-in tools (WebFetch, WebSearch) to enable the agent to:
1. Autonomously fetch content from configured news source URLs
2. Analyze and extract relevant HTA/HEOR/Market Access information
3. Aggregate findings into a structured newsletter
4. Leverage the agent loop architecture for better quality control
5. Use streaming for real-time progress updates to the frontend

The Agent SDK's built-in tools eliminate the need for custom tool implementations while providing production-ready error handling, permissions, and session management.

## Relevant Files
Use these files to implement the feature:

- **lib/claude-api.ts** - Current Claude API integration with flat calls
  - Contains `generateNewsletterWithClaude()` function using `anthropic.messages.create()`
  - Contains `streamNewsletterGeneration()` async generator for streaming
  - Implements ClaudeAPIError custom error handling
  - Integrates with Langfuse observability
  - Needs complete rewrite to use Agent SDK's `query()` function

- **app/api/generate/stream/route.ts** - Streaming generation endpoint
  - Server-Sent Events (SSE) endpoint for real-time newsletter generation
  - Fetches generation config from database
  - Calls `streamNewsletterGeneration()` from claude-api.ts
  - Sends progress events to frontend (status, content, error, complete)
  - Creates newsletter records in database
  - Main integration point for the agent

- **app/api/generate/route.ts** - Non-streaming generation endpoint
  - Legacy endpoint using `generateNewsletterWithClaude()`
  - May be used as fallback or for simpler generations
  - Needs update to use Agent SDK

- **lib/observability/langfuse.ts** - Langfuse tracing integration
  - Contains `withGenerationTrace()` wrapper function
  - Implements token usage tracking
  - Creates generation spans for observability
  - Needs adaptation for Agent SDK's different response structure

- **lib/observability/types.ts** - TypeScript types for observability
  - Defines `ClaudeTracingConfig` interface
  - May need updates for Agent SDK metadata

- **package.json** - Project dependencies
  - Currently has `@anthropic-ai/sdk": "^0.62.0"`
  - Needs `@anthropic-ai/claude-agent-sdk` added

### New Files

- **lib/claude-agent.ts** - New Agent SDK integration module
  - Wrapper around `query()` function from Agent SDK
  - Agent prompt engineering for newsletter generation
  - Streaming response handling
  - Error handling adapted for agent context
  - Integration with Langfuse observability

- **lib/agent-tools.ts** (optional) - Custom MCP tools if needed
  - May be needed for database queries or custom operations
  - Initially, rely on built-in tools (WebFetch, WebSearch, Read, Write)

## Implementation Plan

### Phase 1: Foundation - Add Agent SDK and Create New Module
- Install `@anthropic-ai/claude-agent-sdk` package
- Create new `lib/claude-agent.ts` module with basic structure
- Set up TypeScript types for Agent SDK responses
- Update environment configuration if needed

### Phase 2: Core Implementation - Agent Query Function
- Implement `queryNewsletterAgent()` function using SDK's `query()`
- Configure agent with appropriate built-in tools (WebFetch, WebSearch)
- Design agent prompt that instructs Claude to:
  1. Fetch content from each configured source URL
  2. Extract HTA/HEOR/Market Access relevant information
  3. Analyze and synthesize findings
  4. Generate structured newsletter output
- Implement streaming response handling
- Add error handling with ClaudeAPIError pattern

### Phase 3: Integration - Update API Routes
- Update `app/api/generate/stream/route.ts` to use new agent function
- Adapt Server-Sent Events (SSE) streaming to agent's response format
- Update `app/api/generate/route.ts` for non-streaming fallback
- Ensure database operations (status updates, content storage) work correctly
- Maintain backward compatibility with frontend expectations

### Phase 4: Observability - Langfuse Integration
- Adapt Langfuse tracing for Agent SDK responses
- Update `withGenerationTrace()` or create agent-specific wrapper
- Ensure token usage tracking works with agent responses
- Test trace linking and generation spans

### Phase 5: Testing and Validation
- Unit tests for `queryNewsletterAgent()` function
- Integration tests for API routes
- End-to-end tests for newsletter generation flow
- Verify streaming works correctly
- Validate error handling scenarios
- Test with real news sources

## Step by Step Tasks

### 1. Install Claude Agent SDK Package
- Run `npm install @anthropic-ai/claude-agent-sdk` in `/Users/clazz/Projects/Inovintell/catalyst-newsletter`
- Verify package is added to `package.json` dependencies
- Run `npm install` to ensure lock file is updated

### 2. Create New Agent Module (lib/claude-agent.ts)
- Create new file `/Users/clazz/Projects/Inovintell/catalyst-newsletter/lib/claude-agent.ts`
- Import `query` function from `@anthropic-ai/claude-agent-sdk`
- Import necessary types from Agent SDK
- Define TypeScript interfaces for agent responses (AgentResponse, AgentStreamChunk)
- Set up basic module structure with exports

### 3. Implement Agent Query Function
- Create `queryNewsletterAgent()` function that accepts prompt and tracing config
- Configure `query()` with:
  - Model: Use `process.env.CLAUDE_MODEL` or default to `claude-sonnet-4-5-20250929`
  - System prompt: Newsletter agent instructions
  - Allowed tools: `['WebFetch', 'WebSearch', 'Read', 'Write']`
  - Permission mode: Appropriate setting for autonomous operation
- Design comprehensive agent prompt that:
  - Explains the newsletter generation task
  - Lists all configured source URLs and metadata
  - Instructs agent to fetch content from each URL using WebFetch
  - Provides output format template (matching current newsletter structure)
  - Includes date range and filtering criteria
- Return structured response matching current API expectations

### 4. Implement Streaming Agent Function
- Create `streamNewsletterAgent()` async generator function
- Use SDK's `query()` with streaming enabled
- Yield text chunks as they arrive from the agent
- Track token usage and metadata throughout stream
- Handle tool use events if needed for progress updates
- Implement proper cleanup and error handling in finally block

### 5. Adapt Error Handling for Agent Context
- Reuse or extend existing `ClaudeAPIError` class
- Add agent-specific error types (tool_failure, context_limit, etc.)
- Implement error mapping from Agent SDK errors to ClaudeAPIError
- Ensure error messages include agent prompt and context
- Log full error details server-side while sanitizing client messages

### 6. Create Unit Tests for Agent Module
- Create test file `lib/__tests__/claude-agent.test.ts` (or appropriate test location)
- Mock Agent SDK's `query()` function
- Test `queryNewsletterAgent()` with various configurations
- Test streaming function yields chunks correctly
- Test error handling scenarios (auth failures, rate limits, network errors)
- Verify prompt construction with different source configurations

### 7. Update Streaming API Route (app/api/generate/stream/route.ts)
- Import `streamNewsletterAgent()` instead of `streamNewsletterGeneration()`
- Replace the Claude API call section (lines ~262-284) with agent call
- Maintain SSE event structure (status, content, error, complete)
- Ensure database operations remain functional
- Keep request ID logging for debugging
- Preserve Langfuse traceId passing if applicable

### 8. Update Non-Streaming API Route (app/api/generate/route.ts)
- Read current implementation of `/Users/clazz/Projects/Inovintell/catalyst-newsletter/app/api/generate/route.ts`
- Import `queryNewsletterAgent()` instead of `generateNewsletterWithClaude()`
- Update the generation call to use new agent function
- Ensure response format matches frontend expectations
- Maintain error handling and status updates

### 9. Adapt Langfuse Observability Integration
- Read `lib/observability/langfuse.ts` to understand current tracing
- Create `withAgentTrace()` wrapper function (or adapt existing `withGenerationTrace()`)
- Handle Agent SDK's response structure for token extraction
- Ensure trace linking works (parent trace → agent generation span)
- Update metadata to include agent-specific information (tools used, iterations, etc.)
- Test trace creation and flushing

### 10. Update TypeScript Types
- Review and update `lib/observability/types.ts` if needed
- Add agent-specific type definitions
- Ensure all TypeScript compilation succeeds with no errors
- Update interfaces to reflect Agent SDK response structures

### 11. Integration Testing - API Endpoints
- Test POST to `/api/generate/stream` with real generation config
- Verify SSE events are received correctly by client
- Test POST to `/api/generate` (non-streaming)
- Verify newsletter content is stored in database
- Test error scenarios (missing API key, invalid sources, network failures)
- Validate status transitions (pending → processing → completed/failed)

### 12. End-to-End Testing - Full Newsletter Generation
- Start the application with Docker Compose
- Configure active news sources in the database
- Initiate newsletter generation from the dashboard UI
- Verify agent fetches content from real URLs using WebFetch
- Confirm newsletter contains actual content (not mock data)
- Validate streaming progress updates in UI
- Test copy to clipboard and download functionality
- Verify newsletter appears in archive (`/newsletters`)

### 13. Performance and Observability Testing
- Generate newsletters with varying numbers of sources (1, 5, 10+)
- Monitor Langfuse dashboard for traces and generations
- Verify token usage tracking is accurate
- Check for memory leaks or hanging processes
- Validate error traces are captured correctly
- Ensure trace linking from parent to agent spans works

### 14. Remove Old Implementation (Cleanup)
- Comment out or remove old functions in `lib/claude-api.ts`:
  - `generateNewsletterWithClaude()`
  - `streamNewsletterGeneration()`
- Keep `ClaudeAPIError` class if reused, otherwise migrate to new module
- Remove unused imports from API route files
- Clean up any dead code
- Update comments and documentation

### 15. Update Documentation
- Update README.md section on Claude AI Integration (lines ~32-36)
- Document the agent-based approach and capabilities
- Update environment variable documentation if needed
- Add notes about built-in tools (WebFetch, WebSearch)
- Document any configuration changes required

### 16. Run Full Validation Suite
- Execute all validation commands to ensure zero regressions
- Run TypeScript type checking: `npm run type-check` (if available) or `npx tsc --noEmit`
- Run linting: `npm run lint`
- Build the application: `npm run build`
- Test production build: `npm start` (after build)
- Perform manual smoke tests on all key user flows

## Testing Strategy

### Unit Tests
- **Agent Module Tests** (`lib/claude-agent.ts`)
  - Test `queryNewsletterAgent()` with mocked SDK `query()` function
  - Test streaming function yields correct chunks
  - Test prompt construction with various source configurations
  - Test error handling and mapping to ClaudeAPIError
  - Test token usage extraction from agent responses

- **Error Handling Tests**
  - Authentication failures (401/403)
  - Rate limiting (429)
  - Network errors (ECONNREFUSED, ETIMEDOUT)
  - Agent-specific errors (tool failures, context limits)
  - Malformed responses

### Integration Tests
- **API Route Tests**
  - POST `/api/generate/stream` returns proper SSE stream
  - POST `/api/generate` returns newsletter content
  - Database records are created/updated correctly
  - Status transitions work properly (pending → processing → completed/failed)
  - Error responses have correct format and status codes

- **Observability Tests**
  - Langfuse traces are created
  - Generation spans are linked to parent traces
  - Token usage is tracked accurately
  - Metadata includes agent-specific information
  - Error traces are captured

### Edge Cases
- **Empty or Invalid Source Lists**
  - Generation config with no sources
  - Sources that have been deleted from database
  - Inactive sources that shouldn't be fetched

- **URL Fetch Failures**
  - Sources with invalid URLs (404, 500 errors)
  - Timeout scenarios when fetching content
  - Malformed HTML or content parsing issues
  - Rate-limited source websites

- **Content Quality Issues**
  - Sources with no relevant HTA/HEOR content
  - Sources with paywalled or restricted content
  - Empty or minimal content from sources
  - Non-English content (if not supported)

- **Streaming and Network**
  - Client disconnects mid-stream
  - Server errors during streaming
  - Very large newsletters exceeding token limits
  - Concurrent generation requests

- **API Key and Authentication**
  - Missing ANTHROPIC_API_KEY
  - Invalid or expired API key
  - Insufficient credits in Anthropic account
  - Wrong API key format

## Acceptance Criteria
- [ ] Agent SDK package is installed and imported successfully
- [ ] New `lib/claude-agent.ts` module is created with agent query functions
- [ ] Agent uses built-in WebFetch/WebSearch tools to fetch content from source URLs
- [ ] Newsletter generation produces real content from actual news sources (not mock data)
- [ ] Streaming generation works with Server-Sent Events to frontend
- [ ] Non-streaming generation endpoint works as fallback
- [ ] Error handling maintains same user experience as current implementation
- [ ] Langfuse observability captures agent traces with token usage
- [ ] All TypeScript types compile without errors
- [ ] Database operations (status updates, content storage) work correctly
- [ ] Frontend receives and displays streamed content in real-time
- [ ] Generated newsletters are saved to archive and viewable in `/newsletters`
- [ ] No regressions in existing functionality (source management, auth, etc.)
- [ ] Documentation is updated to reflect agent-based approach

## Validation Commands
Execute every command to validate the feature works correctly with zero regressions.

- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npm install` - Install new dependencies including Agent SDK
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npx tsc --noEmit` - Verify TypeScript compilation with no errors
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npm run lint` - Run linting to ensure code quality
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npm run build` - Build the application to verify production readiness
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && docker-compose up -d` - Start database and application
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npx prisma migrate deploy` - Ensure database schema is up to date
- Manual test: Navigate to `http://localhost:3000/dashboard` and generate a newsletter with 3-5 active sources
- Manual test: Verify streaming progress appears in UI in real-time
- Manual test: Confirm generated newsletter contains real content from source URLs (not mock data)
- Manual test: Check Langfuse dashboard for traces and generation spans with accurate token usage
- Manual test: Test error scenario by removing ANTHROPIC_API_KEY and verifying proper error message
- Manual test: Verify newsletter is saved and viewable in `/newsletters` archive
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && docker-compose down` - Clean up test environment

## Notes

### Key Implementation Considerations

1. **Agent Prompt Engineering**
   - The agent prompt must be comprehensive and explicit about:
     - Using WebFetch tool for each source URL
     - Extracting HTA/HEOR/Market Access relevant information
     - Filtering by date range (though sources may not support this directly)
     - Structuring output in the expected newsletter format
   - Consider using a multi-step prompt: "First, fetch content from all sources. Then, analyze and extract relevant information. Finally, generate the newsletter."

2. **Built-in Tools Usage**
   - WebFetch: Primary tool for retrieving content from source URLs
   - WebSearch: Optional for discovering additional context or recent news
   - Read/Write: May be useful if agent needs to process intermediate data
   - Bash: Generally not needed for newsletter generation

3. **Permission Configuration**
   - Use `permissionMode: 'auto'` or configure specific tool allowlist
   - Ensure agent has permission to use WebFetch and WebSearch
   - Consider security implications of autonomous web fetching

4. **Streaming Considerations**
   - Agent SDK's streaming may include tool use events, not just text chunks
   - Filter for content-type events when streaming to frontend
   - Tool use steps may cause delays; communicate progress to user
   - Consider showing which source is currently being fetched

5. **Token Usage and Costs**
   - Agent operations may use more tokens due to tool calls and iterations
   - Monitor token usage in Langfuse to understand cost implications
   - Consider implementing token limits or budget controls
   - Tool calls count toward input tokens

6. **Backward Compatibility**
   - The Agent SDK approach is a fundamental change, not backward compatible at the code level
   - Ensure frontend expectations (SSE event structure) remain the same
   - Database schema should not require changes
   - API contracts with frontend should remain stable

7. **Environment Variables**
   - Existing `ANTHROPIC_API_KEY` should work with Agent SDK
   - Existing `CLAUDE_MODEL` should be compatible
   - No new environment variables required unless adding custom features

8. **Error Scenarios to Handle**
   - Agent fails to fetch content from one or more sources
   - Agent reaches token limit before completing newsletter
   - Agent cannot find relevant HTA/HEOR content in sources
   - Tool use fails (network errors, timeouts, permission issues)
   - Streaming connection drops mid-generation

9. **Future Enhancements**
   - Custom MCP tools for database queries (fetch source details directly)
   - Agent verification step to validate newsletter quality
   - Multi-turn refinement using agent loop
   - Parallel source fetching for better performance
   - Caching fetched content to reduce costs

10. **Testing with Real Sources**
    - Use actual HTA agency websites from the database
    - Verify content extraction works with various HTML structures
    - Test with sources that require JavaScript rendering (may not work with WebFetch)
    - Consider implementing fallbacks for sources that fail to fetch

### Migration Strategy

This is a **breaking change** at the implementation level, but should be **transparent** to end users. The migration strategy:

1. Implement in a way that maintains the same API contracts with the frontend
2. Keep the same SSE event structure for streaming
3. Maintain the same database schema and operations
4. Preserve error message formats expected by the frontend
5. No changes required to UI components or frontend code

### Dependency Information

- **@anthropic-ai/claude-agent-sdk**: Latest stable version (check npm for current)
- Requires Node.js 18+ (already satisfied based on README)
- Compatible with Next.js 15 (current version in project)
- No conflicts with existing dependencies expected
