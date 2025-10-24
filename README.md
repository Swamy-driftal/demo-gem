# Gemini Integration App

A simple Node.js Express application with Google Gemini AI integration. This app provides a clean interface to interact with Gemini AI through a text input box.

## Features

- 🎨 Modern, responsive UI with gradient design
- 🤖 Google Gemini AI integration
- 📝 Text input with default command
- ⚡ Real-time AI responses
- 🔄 Loading states and error handling
- 📱 Mobile-friendly design

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Get Gemini API Key

1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create a new API key
3. Copy the API key

### 3. Configure Environment

Create a `.env` file in the root directory:

```env
GEMINI_API_KEY=your_actual_api_key_here
PORT=3000
```

Replace `your_actual_api_key_here` with your actual Gemini API key.

### 4. Run the Application

```bash
# Development mode (with auto-restart)
npm run dev

# Or production mode
npm start
```

### 5. Access the Application

Open your browser and go to: `http://localhost:3000`

## How to Use

1. **Default Command**: The text box comes pre-filled with "Hello, how are you?" - this is the default command that will be sent to Gemini.

2. **Custom Input**: You can type your own message in the text box to send to Gemini.

3. **Send Message**: Click the "Send to Gemini" button or press Enter (Ctrl+Enter for new line).

4. **View Response**: The AI response will appear below the input area.

## Project Structure

```
├── server.js          # Express server with Gemini API endpoint
├── package.json       # Dependencies and scripts
├── public/
│   └── index.html     # Main HTML page with UI and JavaScript
└── README.md          # This file
```

## API Endpoints

- `GET /` - Serves the main HTML page
- `POST /api/gemini` - Sends prompt to Gemini AI and returns response

## Dependencies

- **express**: Web framework for Node.js
- **@google/generative-ai**: Google's Gemini AI SDK
- **cors**: Cross-Origin Resource Sharing middleware
- **dotenv**: Environment variable management

## Troubleshooting

### Common Issues

1. **"Failed to generate response from Gemini"**
   - Check if your API key is correctly set in the `.env` file
   - Verify the API key is valid and has proper permissions

2. **"Network Error"**
   - Ensure the server is running on the correct port
   - Check if there are any firewall issues

3. **Port already in use**
   - Change the PORT in your `.env` file to a different number (e.g., 3001)

## License

MIT License - feel free to use this project for your own applications!
