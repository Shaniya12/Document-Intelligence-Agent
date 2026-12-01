# Document Intelligence Agent

## About the Project

I built this project as part of my AI Agentic Engineer internship assessment. The main goal is to make document analysis easier using AI.

Instead of manually reading a document, finding important information, calculating statistics, and preparing reports, the agent is designed to perform these tasks based on the user's instructions.

## Technologies Used
- **n8n:** Workflow automation
- **Google Gemini:** AI planning and analysis
- **JavaScript:** Data processing
- **PDF Extraction:** Extracting document text

## How It Works
1. Receives a document and user's goal.
2. Validates the input and extracts document text.
3. Uses Gemini to create an analysis plan.
4. Executes planned tasks with error-handling logic.
5. Generates a structured report.

## Challenges I Faced

- Understanding how different n8n nodes communicate and pass data.
- Handling PDF uploads and binary data.
- Fixing webhook registration issues during testing.
- Configuring Gemini to generate structured analysis plans.
- Debugging workflow errors by checking individual node outputs.

## What I Learned

This project helped me understand n8n automation, AI model integration, webhook handling, document processing, and debugging. I also learned that building an AI agent requires proper planning, tool integration, and testing.

## Testing Status

Synthetic document testing successfully reached the AI planning stage and generated a structured response. Real PDF upload and complete end-to-end testing are still pending verification.

## Conclusion

This project was a valuable learning experience that helped me understand the practical implementation of AI agents and workflow automation.
