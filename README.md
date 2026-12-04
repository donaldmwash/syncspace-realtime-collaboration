# SyncSpace — Real-Time Collaboration Workspace

SyncSpace is a browser-based collaboration project exploring real-time communication and AI-native collaborative documents.

## Implemented chat features

The current repository includes work for:

- Named chat messages and room history.
- Editing and deleting messages owned by the signed-in/identified sender.
- Attachment selection and shared file previews.
- Server-side attachment filename and file-type validation.
- Reply-to-message references stored with messages.
- Quoted reply previews in the chat interface.

These features are reflected in the repository's implementation commits. Verify the current deployment and environment configuration before using the application with real users or sensitive files.

## Engineering direction

The broader product direction is AI-native collaborative documents: human and AI changes should be represented as conflict-aware Yjs transactions rather than direct DOM mutations. The repository includes Yjs and Socket.IO dependencies, but the full collaborative-document and AI-participant experience should be treated as ongoing development until it is tested end to end.

## Technology

- Next.js 15, React 19 and TypeScript
- Socket.IO client for realtime communication
- Yjs for collaborative state experiments
- Vercel AI SDK dependency for AI integration work
- npm workspaces

## Local development

Requirements: Node.js 20 or newer.

```bash
npm install
npm run dev
```

The web application starts using the workspace script. Realtime service configuration and environment variables must be set according to the application configuration before connecting multiple participants.

## Quality checks

```bash
npm run typecheck
npm test
npm run build
```

## Current status and limitations

- Chat functionality has implementation work for messages, ownership, attachments and replies.
- Do not assume offline messaging or mesh networking is available.
- Do not use the application for sensitive production documents until authentication, authorization, attachment storage, retention and deployment security have been reviewed.
- Full Yjs document collaboration and AI participant editing remain development goals and require end-to-end verification.

## Author

**Donald Mwashegha** · [GitHub](https://github.com/donaldmwash)
