# Bug: Error Message Not Displayed During Newsletter Generation

## Bug Description
When generating a newsletter from a single source and an error occurs, the error message is briefly displayed in the spinner component but immediately disappears. The user sees the "Error generating newsletter" status text appear momentarily in the GenerationProgress component, but the component is hidden almost instantly because the generating state is set to false immediately after displaying the error. This leaves users without meaningful error information and no understanding of what went wrong.

**Expected Behavior**: Error messages should be clearly visible to the user with sufficient detail about what went wrong, persisting long enough to be read or using a permanent notification mechanism (toast).

**Actual Behavior**: Error message appears briefly in the spinner and then disappears when the GenerationProgress component is hidden, leaving no trace of what error occurred.

## Problem Statement
The error handling in the newsletter generation flow has three critical issues:
1. The error event handler in the dashboard sets `setGenerating(false)` immediately, which hides the GenerationProgress component and the error message it displays
2. Error messages are only shown in the transient GenerationProgress component without using the available Toast notification system for persistent user feedback
3. Error messages expose technical details (API errors, stack traces, error codes) directly to users instead of showing user-friendly messages with reference IDs for support

## Solution Statement
Implement proper error handling that:
1. Displays user-friendly error messages using the Toast notification system to ensure they persist and are visible to users
2. Includes request ID/session ID in user-facing messages so users can reference them when contacting support
3. Logs detailed technical error information (API errors, stack traces, error codes) server-side only for developer debugging
4. Keeps the GenerationProgress component visible for a few seconds when errors occur before resetting state
5. Maps technical errors to helpful, actionable user messages without exposing implementation details

## Steps to Reproduce
1. Navigate to the Dashboard (`/dashboard`)
2. Select one news source
3. Click "Generate Newsletter"
4. Trigger an error condition (e.g., invalid API key, network failure, missing source data)
5. Observe the "Error generating newsletter" message appears briefly in the spinner
6. Notice the error message disappears immediately with no persistent notification
7. User has no information about what went wrong

## Root Cause Analysis

### Primary Cause
In `/Users/clazz/Projects/Inovintell/catalyst-newsletter/app/dashboard/page.tsx` at lines 131-136, the error event handler sets `setGenerating(false)` immediately:

```typescript
eventSource.addEventListener('error', (event: any) => {
  const data = event.data ? JSON.parse(event.data) : {}
  setGenerationStatus(data.message || 'Error generating newsletter')
  eventSource.close()
  setGenerating(false)  // <-- This immediately hides the GenerationProgress component
})
```

When `generating` becomes false, the GenerationProgress component is unmounted (line 196-198), causing the error message to vanish.

### Secondary Causes
1. **No Toast Integration**: The codebase has a Toast notification system (`/Users/clazz/Projects/Inovintell/catalyst-newsletter/components/Toast.tsx`) but it's not being used for error notifications in the generation flow
2. **Limited Error Detail**: The backend error event (lines 274-277 in `/Users/clazz/Projects/Inovintell/catalyst-newsletter/app/api/generate/stream/route.ts`) only sends a generic message without specific details about API failures, validation errors, or configuration issues
3. **No Error Persistence**: There's no mechanism to keep error information visible after the generation flow completes

## Relevant Files
Use these files to fix the bug:

- **`/Users/clazz/Projects/Inovintell/catalyst-newsletter/app/dashboard/page.tsx`** - Main dashboard component handling newsletter generation and error display. This is where the error event handler immediately hides the progress component.

- **`/Users/clazz/Projects/Inovintell/catalyst-newsletter/components/GenerationProgress.tsx`** - Progress indicator component that displays status messages. Currently shows errors but gets hidden too quickly.

- **`/Users/clazz/Projects/Inovintell/catalyst-newsletter/components/Toast.tsx`** - Toast notification system available but not currently used for generation errors. Should be integrated for persistent error messages.

- **`/Users/clazz/Projects/Inovintell/catalyst-newsletter/app/api/generate/stream/route.ts`** - Server-side streaming route that sends error events. Should provide more detailed error information including API error types, validation failures, etc.

- **`/Users/clazz/Projects/Inovintell/catalyst-newsletter/lib/claude-api.ts`** - Claude API integration that throws generic errors. Should preserve specific error details from the Anthropic SDK for better debugging.

## Step by Step Tasks

### Step 1: Add Request ID Generation and User-Friendly Error Messages
- Update `/Users/clazz/Projects/Inovintell/catalyst-newsletter/app/api/generate/stream/route.ts` to generate unique request IDs using `crypto.randomUUID()` at the start of the POST handler
- Log the request ID at the start of request processing for tracking
- In the catch block (lines 262-277), log full technical error details (API errors, stack traces, error codes) with request ID server-side
- Send error events with user-friendly messages only: "We encountered an issue generating your newsletter. Reference ID: {requestId}"
- Remove all technical details from client-facing error events

### Step 2: Update Claude API Error Handling for User-Friendly Messages
- Update `/Users/clazz/Projects/Inovintell/catalyst-newsletter/lib/claude-api.ts` to log full technical error details from the Anthropic SDK server-side
- Extract and log error codes, status codes, and specific error messages for developer debugging
- Throw errors with user-friendly messages only (no technical details)
- Map common error scenarios to helpful user messages: "Service temporarily unavailable" instead of "API rate limit exceeded"
- Include request context (if available) in server logs for correlation with request IDs

### Step 3: Integrate Toast Notifications with User-Friendly Messages
- Update `/Users/clazz/Projects/Inovintell/catalyst-newsletter/app/dashboard/page.tsx` to import and use the `showToast` helper
- In the error event handler (lines 131-136), extract the user-friendly message and request ID from the error event
- Call `showToast()` with message format: "Unable to generate newsletter. Please contact support with Reference ID: {requestId}"
- Remove any technical error details from the UI - only show user-friendly messages with request IDs
- Keep the existing `setGenerationStatus()` call for consistency

### Step 4: Add Error Display Delay
- Update the error event handler in `/Users/clazz/Projects/Inovintell/catalyst-newsletter/app/dashboard/page.tsx`
- Instead of calling `setGenerating(false)` immediately, add a setTimeout delay (e.g., 3 seconds)
- This allows users to see the error in the GenerationProgress component before it's hidden
- The Toast will persist beyond this delay to ensure visibility

### Step 5: Enhance GenerationProgress Error State
- Update `/Users/clazz/Projects/Inovintell/catalyst-newsletter/components/GenerationProgress.tsx` to visually distinguish error states
- Add a prop to indicate error vs normal status
- Show error-specific styling (red colors, error icon) when in error state
- Make error messages more prominent with larger text or highlighting

### Step 6: Add User-Friendly Error Recovery Guidance
- In the toast messages, include actionable guidance without exposing technical details
- For all errors, provide the request ID for support reference
- Use generic, helpful messages like "Please try again later" or "Please contact support"
- Avoid exposing API details, authentication failures, or system configuration issues
- Provide contact support instructions with the reference ID instead of technical troubleshooting steps

### Step 7: Run Validation Commands
- Run all validation commands listed below to ensure the bug is fixed with zero regressions
- Test error scenarios (invalid API key, network failure, missing sources)
- Verify toast notifications appear and persist with user-friendly messages
- Confirm error messages include request IDs but no technical details
- Verify server logs contain full technical error details with matching request IDs
- Ensure GenerationProgress shows errors before hiding

## Validation Commands
Execute every command to validate the bug is fixed with zero regressions.

- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npm run type-check` - Verify TypeScript compilation
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npm run lint` - Check for linting errors
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npm run build` - Ensure production build succeeds

### Manual Testing Checklist
After code changes, manually test these scenarios:

1. **Invalid API Key Error**
   - Set an invalid `ANTHROPIC_API_KEY` in `.env.local`
   - Generate a newsletter
   - Verify toast appears with user-friendly message and request ID (no technical details like "Invalid API key")
   - Verify error persists in toast for 3+ seconds
   - Verify GenerationProgress shows error before disappearing
   - Check server logs to confirm technical error details are logged with matching request ID

2. **Missing API Key Error**
   - Remove `ANTHROPIC_API_KEY` from `.env.local`
   - Generate a newsletter
   - Verify mock generation fallback works OR toast shows user-friendly error with request ID
   - Verify message is helpful without exposing configuration details
   - Check server logs for technical details with request ID

3. **Network Failure**
   - Disconnect network or use browser DevTools to simulate offline
   - Generate a newsletter
   - Verify toast shows user-friendly error message with request ID
   - Verify message is helpful (e.g., "Please try again later") without technical network details
   - Check server logs for technical error details with request ID

4. **No Sources Selected**
   - Deselect all sources
   - Attempt to generate newsletter
   - Verify validation prevents generation OR shows appropriate error

5. **Single Source Success**
   - Select exactly one valid source
   - Generate newsletter with valid API key
   - Verify successful generation works
   - Verify no regression in happy path

## Notes
- The codebase already has a Toast notification system but it's not integrated into the generation error flow
- The README.md mentions "Toast notifications" as an implemented feature (line 63) but they're not being used for generation errors
- Consider adding a "Dismiss" button to error toasts for better UX
- The error handling in the non-streaming endpoint (`/api/generate/route.ts`) should also be reviewed and updated for consistency
- Consider adding error tracking/logging to capture these errors for debugging (e.g., Sentry, LogRocket)
- The fallback to mock generation on API errors (lines 209-226 in stream route) is good but should be more visible to users
- **IMPORTANT**: All user-facing error messages must be friendly and include request IDs for support reference. Technical details (API errors, stack traces, error codes) must only be logged server-side for developer debugging
- Request IDs should be generated using `crypto.randomUUID()` and included in both server logs and user-facing messages for correlation
