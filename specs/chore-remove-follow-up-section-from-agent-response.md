# Chore: Remove Follow-Up Section from Claude Agent SDK Response

## Chore Description
The Claude Agent SDK generates newsletters that include an unwanted follow-up section at the end asking "Would you like me to: Expand the source list..., Adjust the monitoring parameters..., Add additional specialized sources...". This conversational follow-up is not appropriate for a generated newsletter report and should be suppressed. The newsletter should end cleanly without offering additional actions or questions.

## Relevant Files
Use these files to resolve the chore:

### `/Users/clazz/Projects/Inovintell/catalyst-newsletter/lib/claude-agent.ts`
- Contains the `streamNewsletterAgent` function that sets up the agent query with system prompts
- Line 178-187: Defines the systemPrompt that instructs the agent how to behave
- This is where we need to add explicit instructions to prevent follow-up questions

### `/Users/clazz/Projects/Inovintell/catalyst-newsletter/lib/agent-manager.ts`
- Contains the `generatePromptTemplate` function that creates the newsletter generation instructions
- Line 83-177: Defines the complete prompt template used by the agent
- This is where we need to add instructions in the final output guidelines

### `/Users/clazz/Projects/Inovintell/catalyst-newsletter/app/api/generate/stream/route.ts`
- Contains the newsletter generation endpoint that uses the Claude Agent
- Line 210-255: Builds the final agent prompt with instructions
- May need to add final reminder about output format before sending to the agent

## Step by Step Tasks
IMPORTANT: Execute every step in order, top to bottom.

### Step 1: Update System Prompt in claude-agent.ts
Modify the system prompt in the `streamNewsletterAgent` function to explicitly instruct the model NOT to include follow-up questions or suggestions:
- Locate the systemPrompt parameter in `/Users/clazz/Projects/Inovintell/catalyst-newsletter/lib/claude-agent.ts` at line 178
- Add clear instructions after the existing prompt that state:
  - "Do NOT include any follow-up questions or suggestions at the end of the newsletter"
  - "Do NOT ask if the user would like additional actions"
  - "Provide ONLY the newsletter content as specified, with no conversational additions"
  - "End the newsletter cleanly with the last content section"

### Step 2: Update Prompt Template in agent-manager.ts
Add explicit output format instructions to the prompt template to reinforce no follow-ups:
- Locate the `generatePromptTemplate` function in `/Users/clazz/Projects/Inovintell/catalyst-newsletter/lib/agent-manager.ts` at line 83
- In the "Generate Newsletter-Ready Output" section (around line 156-161), add a new instruction:
  - Add a note that the output should be complete and final
  - Specify that no follow-up questions, suggestions, or conversational elements should be included
  - State that the newsletter should end with the final content section without any additional commentary

### Step 3: Add Final Instructions in route.ts
Strengthen the agent prompt instructions in the API route before sending to the agent:
- Locate the agentPrompt construction in `/Users/clazz/Projects/Inovintell/catalyst-newsletter/app/api/generate/stream/route.ts` at line 210
- After the template section (around line 255), add a final instruction block:
  - "IMPORTANT: Provide ONLY the newsletter content in the format specified above"
  - "Do NOT include any follow-up questions like 'Would you like me to...'"
  - "Do NOT offer additional actions or suggestions"
  - "The newsletter should be complete and ready to publish as-is"

### Step 4: Test with a Newsletter Generation
Validate that the changes work correctly:
- Start the development server if not already running
- Generate a test newsletter through the UI
- Verify that the generated newsletter ends cleanly without any "Would you like me to..." sections
- Check that the newsletter still contains all expected sections (Executive Highlights, HTA Agency Decisions, etc.)
- Confirm the newsletter maintains proper formatting and quality

## Validation Commands
Execute every command to validate the chore is complete with zero regressions.

- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npm run build` - Verify TypeScript compilation succeeds with no errors
- Manual test: Generate a newsletter through the UI and verify no follow-up section appears in the output
- Visual inspection: Review the generated newsletter to ensure it ends cleanly with the last content section

## Notes
- The issue is caused by Claude's default conversational behavior where it offers follow-up actions
- The solution is to add explicit instructions in multiple places (system prompt, template, and final prompt) to reinforce the desired output format
- This is a prompt engineering fix, not a code logic change
- The instructions should be clear and emphatic to override the model's default behavior
- Consider that the model may still try to be helpful, so multiple reinforcement points are necessary
- The changes should not affect the quality or completeness of the newsletter content itself, only remove the unwanted conversational follow-up
