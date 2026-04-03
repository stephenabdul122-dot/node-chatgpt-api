# Node ChatGPT API

A Node.js client library for interacting with ChatGPT and Bing AI through multiple interfaces. This library provides programmatic access to ChatGPT via OpenAI's API, browser-based ChatGPT, and Microsoft's Bing AI.

## Features

- **Multiple AI Clients**: Support for ChatGPT (OpenAI API), ChatGPT Browser, and Bing AI
- **REST API Server**: Built-in Fastify-based API server with streaming support
- **CLI Tool**: Interactive command-line interface
- **Conversation Management**: Persistent conversation history with caching
- **Streaming Responses**: Real-time streaming of AI responses
- **Flexible Configuration**: Extensive customization options for each client

## Installation

```bash
npm install @waylaidwanderer/chatgpt-api
```

## Quick Start

### Using as a Library

```javascript
import { ChatGPTClient } from '@waylaidwanderer/chatgpt-api';

const client = new ChatGPTClient('your-openai-api-key');

const response = await client.sendMessage('Hello, how are you?');
console.log(response.response);
```

### Using the API Server

1. Copy the settings template:
```bash
cp settings.example.js settings.js
```

2. Edit `settings.js` with your API keys and configuration

3. Start the server:
```bash
npm start
```

4. Make API requests:
```bash
curl -X POST http://localhost:3000/conversation \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello, world!"}'
```

### Using the CLI

```bash
npm run cli
```

## Configuration

Create a `settings.js` file based on `settings.example.js`. The main configuration options include:

### ChatGPT Client (OpenAI API)
```javascript
chatGptClient: {
  openaiApiKey: process.env.OPENAI_API_KEY,
  modelOptions: {
    model: 'gpt-3.5-turbo',
    temperature: 0.8,
  },
  // ... other options
}
```

### Bing AI Client
```javascript
bingAiClient: {
  userToken: 'your-bing-user-token',
  cookies: 'your-bing-cookies',
  // ... other options
}
```

### ChatGPT Browser Client
```javascript
chatGptBrowserClient: {
  accessToken: 'your-chatgpt-access-token',
  // ... other options
}
```

## API Reference

### ChatGPTClient

#### Constructor
```javascript
new ChatGPTClient(apiKey, options, cacheOptions)
```

#### sendMessage(message, options)
Sends a message to ChatGPT and returns the response.

**Parameters:**
- `message` (string): The message to send
- `options` (object): Optional parameters including:
  - `conversationId`: Continue an existing conversation
  - `parentMessageId`: Specify parent message for context
  - `systemMessage`: Set system instructions
  - `onProgress`: Callback for streaming responses

**Returns:** Promise resolving to response object with `response`, `conversationId`, and `messageId`

### BingAIClient

#### Constructor
```javascript
new BingAIClient(options)
```

#### sendMessage(message, options)
Sends a message to Bing AI.

**Parameters:**
- `message` (string): The message to send
- `options` (object): Optional parameters for conversation management

### ChatGPTBrowserClient

#### Constructor
```javascript
new ChatGPTBrowserClient(options)
```

#### sendMessage(message, options)
Sends a message using browser-based ChatGPT access.

## API Server Endpoints

### POST /conversation
Send a message to the AI and get a response.

**Request Body:**
```json
{
  "message": "Your message here",
  "conversationId": "optional-conversation-id",
  "clientOptions": {},
  "stream": false
}
```

**Response:**
```json
{
  "response": "AI response",
  "conversationId": "conversation-id",
  "messageId": "message-id"
}
```

### GET /ping
Health check endpoint returning current timestamp.

## CLI Commands

The CLI provides an interactive interface with the following commands:
- `message`: Send a message
- `conversation`: List/manage conversations
- `clear`: Clear conversation history
- `help`: Show available commands

## Examples

### Basic ChatGPT Usage
```javascript
import { ChatGPTClient } from '@waylaidwanderer/chatgpt-api';

const client = new ChatGPTClient(process.env.OPENAI_API_KEY);

const response = await client.sendMessage('What is the capital of France?');
console.log(response.response); // "The capital of France is Paris."
```

### Streaming Responses
```javascript
const response = await client.sendMessage('Tell me a story', {
  onProgress: (token) => {
    process.stdout.write(token);
  }
});
```

### Bing AI Usage
```javascript
import { BingAIClient } from '@waylaidwanderer/chatgpt-api';

const client = new BingAIClient({
  userToken: process.env.BING_USER_TOKEN
});

const response = await client.sendMessage('Search for Node.js documentation');
```

### API Server with Streaming
```bash
curl -X POST http://localhost:3000/conversation \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello", "stream": true}'
```

## Docker Support

Build and run with Docker:

```bash
docker build -t chatgpt-api .
docker run -p 3000:3000 -v $(pwd)/settings.js:/app/settings.js chatgpt-api
```

Or using Docker Compose:

```bash
docker-compose up
```

## Environment Variables

- `OPENAI_API_KEY`: Your OpenAI API key
- `API_PORT`: Port for the API server (default: 3000)
- `API_HOST`: Host for the API server (default: localhost)
- `STORAGE_FILE_PATH`: Path to cache file (default: ./cache.json)

## Caching

The library supports conversation caching using Keyv. By default, conversations are stored in memory. To persist conversations to a file:

```javascript
import { KeyvFile } from 'keyv-file';

const cacheOptions = {
  store: new KeyvFile({ filename: 'conversations.json' })
};

const client = new ChatGPTClient(apiKey, options, cacheOptions);
```

## Security Considerations

- Never commit API keys or tokens to version control
- Be cautious when using reverse proxy URLs as they may expose your credentials
- Use environment variables for sensitive configuration
- Consider the risks of exposing the API server publicly

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Run `npm test` to ensure code quality
6. Submit a pull request

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Disclaimer

This project is not affiliated with OpenAI or Microsoft. Use at your own risk and in accordance with the respective service terms of use.