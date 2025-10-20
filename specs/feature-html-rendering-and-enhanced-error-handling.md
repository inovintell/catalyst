# Feature: HTML Rendering and Enhanced Error Handling

## Feature Description
Transform the newsletter output page to render generated content as clean, professional HTML instead of plain text markdown. Provide users with the ability to download content in markdown format while viewing it in a beautifully formatted HTML layout. Additionally, improve error handling to display the agent prompt back to users when Claude API errors occur (insufficient credits, authentication failures, rate limits, or other foundation model issues) instead of showing a mock newsletter response.

## User Story
As a healthcare professional using the Catalyst Newsletter Generator
I want to view my generated newsletters in a clean, professional HTML format with proper typography, headings, and styling
So that I can immediately read and share professional-looking content, while still having the option to download the raw markdown for further editing

As a system administrator or newsletter generator
I want to see the exact agent prompt that was sent to Claude when API errors occur
So that I can debug issues, verify configuration, and understand why the generation failed without receiving misleading mock content

## Problem Statement
Currently, the newsletter output page (app/newsletters/output/page.tsx:114) displays generated content as plain text in a monospace font within a gray background, making it difficult to read and unprofessional for direct consumption. Users cannot appreciate the structure, hierarchy, and formatting of the generated newsletter without downloading the markdown file first.

Additionally, when Claude API errors occur due to insufficient credits, authentication issues, or rate limits, the system falls back to mock generation (app/api/generate/stream/route.ts:224), which masks the real problem. Users receive sample content instead of understanding that an API error occurred and what prompt was being used, making debugging and troubleshooting difficult.

## Solution Statement
Implement a robust markdown-to-HTML rendering system using react-markdown with remark-gfm for GitHub-flavored markdown support. Create professional typography styles using Tailwind's prose classes to render headings, lists, links, and formatted text beautifully. Maintain the download functionality for markdown format while presenting content in HTML.

For error handling, modify the Claude API error flow to return the agent prompt and error details instead of mock content. Create a new error UI component that displays the prompt used, error type, and actionable next steps for users. This provides transparency and enables effective debugging while maintaining a professional user experience.

## Relevant Files
Use these files to implement the feature:

- **app/newsletters/output/page.tsx** (lines 112-118) - Currently displays raw markdown in a monospace font; needs to be converted to render HTML using react-markdown with proper styling
- **app/api/generate/stream/route.ts** (lines 204-248) - Contains Claude API integration and error handling; currently falls back to mock generation on errors, needs to return agent prompt and error details instead
- **lib/claude-api.ts** (lines 46-72, 98-124) - Core Claude API wrapper with error handling; needs to preserve and pass through detailed error information including prompts
- **components/GenerationProgress.tsx** - Progress indicator component; may need enhancement to show error states with prompt display
- **app/globals.css** - Global styles; will add custom prose styles for newsletter HTML rendering

### New Files
- **components/NewsletterRenderer.tsx** - New component to handle markdown-to-HTML rendering with proper styling and structure
- **components/ErrorPromptDisplay.tsx** - New component to display agent prompts and error details when Claude API fails
- **lib/markdown-utils.ts** - Utility functions for markdown processing and sanitization

## Implementation Plan

### Phase 1: Foundation
Install and configure markdown rendering dependencies (react-markdown, remark-gfm, rehype-raw for HTML support). Set up TypeScript types and create utility functions for markdown processing. Establish custom prose styles in globals.css that align with InovIntell branding (blue/green gradient theme).

### Phase 2: Core Implementation
Build the NewsletterRenderer component with react-markdown integration, implementing custom renderers for headings, links, lists, and code blocks. Create the ErrorPromptDisplay component to show agent prompts and error details with proper formatting and user guidance. Update the claude-api.ts error handling to preserve and return prompt information alongside error details.

### Phase 3: Integration
Integrate NewsletterRenderer into the output page, replacing the plain text display while maintaining all existing functionality (copy to clipboard, download, refine). Modify the generate/stream API route to return structured error responses with prompts instead of mock content. Update error event handling in the frontend to display the ErrorPromptDisplay component when API failures occur.

## Step by Step Tasks

### 1. Install Dependencies and Setup
- Install react-markdown, remark-gfm, and rehype-sanitize packages using npm
- Update package.json with new dependencies
- Create lib/markdown-utils.ts with utility functions for markdown sanitization and processing

### 2. Create Newsletter Renderer Component
- Create components/NewsletterRenderer.tsx with react-markdown integration
- Implement custom component renderers for h1, h2, h3, h4, ul, ol, li, a, code, pre elements
- Add proper TypeScript interfaces for component props
- Style using Tailwind prose classes with InovIntell color scheme
- Add support for GFM (tables, strikethrough, task lists) using remark-gfm

### 3. Enhance Global Styles
- Add custom prose styles to app/globals.css for newsletter rendering
- Define heading styles with InovIntell gradient colors for h1/h2
- Set up link styles with hover effects matching brand colors
- Configure list styles with proper spacing and bullets
- Add code block styles with syntax highlighting background

### 4. Create Error Prompt Display Component
- Create components/ErrorPromptDisplay.tsx to display agent prompts and errors
- Design collapsible sections for prompt display (collapsed by default)
- Add error type detection and user-friendly messaging
- Include actionable next steps (check API key, add credits, contact support)
- Style with warning/error colors and clear visual hierarchy
- Add copy-to-clipboard functionality for the prompt

### 5. Update Claude API Error Handling
- Modify lib/claude-api.ts to create custom error objects that include the prompt
- Update generateNewsletterWithClaude to throw errors with prompt context
- Update streamNewsletterGeneration to include prompt in error information
- Create typed error interfaces (ClaudeAPIError with prompt, status, message fields)
- Ensure errors preserve all debugging information while remaining user-friendly

### 6. Modify Stream API Route Error Flow
- Update app/api/generate/stream/route.ts to remove mock generation fallback
- Change error handling (lines 213-243) to send 'prompt_error' event type
- Include agent prompt, error details, and error type in the event payload
- Remove generateMockNewsletter calls from error catch blocks
- Update database record to store error details instead of mock content

### 7. Update Output Page Component
- Replace plain text display in app/newsletters/output/page.tsx with NewsletterRenderer
- Add error state handling for when content includes error information
- Conditionally render ErrorPromptDisplay when errors are detected
- Maintain existing copy to clipboard functionality (works with HTML)
- Maintain existing download functionality (downloads original markdown)
- Update UI to show "View as HTML / View as Markdown" toggle option

### 8. Add HTML Download Option
- Add new download handler for HTML format in output page
- Generate standalone HTML file with embedded styles
- Include InovIntell branding and proper document structure
- Offer both "Download Markdown" and "Download HTML" buttons

### 9. Update Generation Progress Component
- Enhance components/GenerationProgress.tsx to handle error states with prompts
- Add visual distinction between API errors and other errors
- Display brief error message with link to view full prompt details
- Update error icons and messaging to be more descriptive

### 10. Add Error Handling Tests
- Create tests for ErrorPromptDisplay component rendering
- Test error detection and user message mapping
- Verify prompt display and copy functionality works correctly
- Test that mock generation is not called when errors occur

### 11. Add Rendering Tests
- Create tests for NewsletterRenderer component
- Test markdown-to-HTML conversion for all supported elements
- Verify custom component renderers work correctly
- Test sanitization of user-generated content
- Verify GFM features (tables, task lists) render properly

### 12. Run Validation Commands
- Execute all validation commands to ensure feature works correctly with zero regressions
- Verify newsletter generation with valid API key renders HTML correctly
- Verify newsletter generation with invalid API key shows prompt and error
- Test download functionality for both markdown and HTML formats
- Test responsive design on mobile and desktop viewports

## Testing Strategy

### Unit Tests
- **NewsletterRenderer Component Tests**
  - Test markdown parsing and HTML output generation
  - Test custom component renderers (headings, links, lists, code)
  - Test sanitization prevents XSS attacks
  - Test GFM feature rendering (tables, strikethrough, task lists)
  - Test empty/null content handling

- **ErrorPromptDisplay Component Tests**
  - Test error type detection and message mapping
  - Test prompt display with collapse/expand functionality
  - Test copy-to-clipboard for prompts
  - Test different error scenarios (401, 429, insufficient credits)
  - Test actionable next steps display

- **Markdown Utilities Tests**
  - Test markdown sanitization functions
  - Test HTML generation helpers
  - Test edge cases (malformed markdown, HTML injection attempts)

### Integration Tests
- **Output Page Integration Tests**
  - Test successful newsletter generation displays HTML correctly
  - Test API error displays ErrorPromptDisplay instead of mock content
  - Test toggle between HTML and markdown views
  - Test download functionality for both formats
  - Test copy to clipboard works with HTML content
  - Test refine functionality still works with HTML rendering

- **API Route Integration Tests**
  - Test generate/stream route with valid API key returns content
  - Test generate/stream route with invalid API key returns prompt and error
  - Test generate/stream route with insufficient credits returns prompt and error
  - Test generate/stream route with rate limit returns prompt and error
  - Test database records store appropriate data for errors vs. successes

### Edge Cases
- Very long newsletters (10,000+ words) render without performance issues
- Markdown with deeply nested lists and headings renders correctly
- Malformed markdown doesn't break the page rendering
- Special characters and Unicode in content display correctly
- Large code blocks maintain proper formatting and scrolling
- Images in markdown (if any) are handled gracefully
- Empty newsletter content shows appropriate message
- Concurrent API errors don't cause race conditions
- Prompt display handles very long prompts (10,000+ characters) with scrolling
- Network timeouts show appropriate error messages with prompts
- Multiple sequential generations maintain correct state

## Acceptance Criteria
1. Generated newsletters render as clean, professional HTML with proper typography, headings, lists, and formatting
2. All markdown features (headings, bold, italic, lists, links, code blocks, tables) render correctly as HTML
3. Users can download newsletters in markdown format (.md file) with original content preserved
4. Users can download newsletters in HTML format (.html file) with embedded styling
5. Copy to clipboard functionality works with HTML-rendered content
6. When Claude API errors occur (authentication, credits, rate limits), users see the agent prompt that was used
7. Error display includes error type, user-friendly message, and actionable next steps
8. Mock generation is completely removed from error handling flow
9. Error prompt display includes a collapsible section showing the full prompt with copy functionality
10. Refine content functionality continues to work with HTML rendering
11. Responsive design works correctly on mobile and desktop devices
12. Performance remains acceptable even with long newsletters (renders in < 2 seconds)
13. All existing functionality (navigation, metadata display, back to dashboard) remains intact
14. Visual design maintains InovIntell branding (blue/green gradient theme)
15. Zero regressions in existing newsletter generation and management features

## Validation Commands
Execute every command to validate the feature works correctly with zero regressions.

```bash
# Navigate to project directory
cd /Users/clazz/Projects/Inovintell/catalyst-newsletter

# Install new dependencies
npm install

# Verify TypeScript compilation with no errors
npx tsc --noEmit

# Run linting to ensure code quality
npm run lint

# Build the application to verify production build succeeds
npm run build

# Start development server for manual testing
npm run dev
# Then manually test:
# 1. Generate newsletter with valid API key - verify HTML rendering
# 2. Generate newsletter with invalid API key - verify prompt display
# 3. Download markdown - verify content is correct
# 4. Download HTML - verify standalone HTML file works
# 5. Copy to clipboard - verify HTML content copies correctly
# 6. Refine content - verify refinement flow still works
# 7. Test responsive design on different viewport sizes

# Start Docker services for integration testing
docker-compose up -d

# Run database migrations if needed
npx prisma migrate dev

# Check application health
curl http://localhost:3000/api/health

# Test newsletter generation API endpoint (with valid key in .env)
# This will verify the streaming API works correctly

# Stop Docker services after testing
docker-compose down
```

## Notes

### Dependencies Added
- **react-markdown** (^9.0.0) - Core markdown to React component rendering
- **remark-gfm** (^4.0.0) - GitHub Flavored Markdown support (tables, strikethrough, task lists)
- **rehype-sanitize** (^6.0.0) - Sanitize HTML to prevent XSS attacks

### Design Considerations
- The prose classes from Tailwind provide excellent baseline typography, but we'll customize them to match InovIntell's blue (#0EA5E9) and green (#10B981) brand colors
- Error prompt display should be collapsed by default to avoid overwhelming users, but easily expandable for debugging
- HTML download should create a standalone file with embedded CSS so it can be shared and viewed independently
- Consider adding a "View Source" toggle to let advanced users see the raw markdown alongside the HTML
- Future enhancement: Add print-specific CSS for high-quality PDF generation from browser print dialog

### Security Considerations
- Use rehype-sanitize to prevent XSS attacks if user-generated content ever makes it into markdown
- Validate that download functionality doesn't allow path traversal attacks
- Ensure error messages don't expose sensitive API keys or internal system details
- Agent prompts may contain source URLs - ensure they're safe to display

### Performance Considerations
- react-markdown is performant for newsletters up to ~50,000 words
- Consider implementing virtual scrolling if newsletters exceed 100,000 words
- Memoize NewsletterRenderer to prevent unnecessary re-renders
- Lazy load ErrorPromptDisplay component to reduce initial bundle size

### Backward Compatibility
- Existing newsletters in the database remain unchanged (markdown stored as-is)
- Rendering transformation happens on the client side, no database migrations needed
- Existing download and copy functionality continues to work
- All existing API contracts remain the same

### Future Enhancements
- Add email export functionality (HTML email template)
- Implement syntax highlighting for code blocks in newsletters
- Add table of contents generation for long newsletters
- Implement collaborative editing with comments on rendered HTML
- Add version comparison view showing diffs between refinements
