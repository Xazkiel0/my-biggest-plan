### Project Stack Base

| Name                       | Choice                                       | Type                                                                            | Props                             |
| -------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------- | --------------------------------- |
| Mode :                     | Frontend                                     | Enum                                                                            | Options:<br>[Frontend \| Backend] |
| Programming Language :     | JavaScript                                   | Enum \| Selectable                                                              | Options: [JS \| TS]               |
| Framework :                | NextJS                                       | Enum \| Selectable                                                              | Options: [...]                    |
| Dependencies :             | 1. React Query<br>2. TailwindCSS<br>3. [...] | JSON\<Array\<Object\<String('name'), String('Link')>>>                          |                                   |
| PRD Document               |                                              |                                                                                 |                                   |
| Sources                    |                                              |                                                                                 |                                   |
| AI Agent Skills (callable) |                                              | Array of object<br><br>notes: can be manual or automatic calls based on context |                                   |
| Rules/Workflow             |                                              |                                                                                 |                                   |

### Container Node 

- Actions (buttons)
	1. simulate page flow


### Item Node 
- Actions (buttons)
	1. Run Code 
		1. Frontend
			1. preview (dark & light mode)
			2. build
		2. backend
			1. preview (but it is ui-interactive logic function) with args as input function if exist, if exist the mock-data is depend on args datatype.
	2. Minimize/Maximize Node, to make comfort vibe code process if enabled chat mode
	3. node props and setting
	4. Fix Lint & Format Document Prettier
	5. Unit Testing
	6. Create and add documentation

### Chat Contexts (per-item-node)

#### Inputs that help AI
1. Dependencies Multiselect (based on stack list or auto added when it appears in chat)
2. Automatic agent Skill (on/off)
3. Callable Agent Skill Multiselect
4. AI Response Format Instruction File (optional)
5. Chat Mode (Plan (primary)/Ask/Direct/Approval TODO/Brainstorm/Codemaps)
6. MCP Servers Multiselect
7. Proactive Questioning