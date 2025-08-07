# WhatsApp Web Clone

A full-stack WhatsApp Web clone built with React, Node.js, Express, MongoDB, and Socket.IO. This application processes WhatsApp Business API webhook payloads and displays them in a real-time chat interface that closely mimics WhatsApp Web.

## 🚀 Features

- **Real-time messaging** with Socket.IO
- **WhatsApp Web-like UI** with responsive design  
- **Webhook payload processing** for WhatsApp Business API
- **Message status tracking** (sent, delivered, read)
- **Media message support** (images, audio, video, documents)
- **Conversation grouping** by user (wa_id)
- **MongoDB integration** with proper schema design
- **RESTful API** for message and user management
- **Mobile-friendly responsive design**

## 🛠️ Tech Stack

### Backend
- Node.js
- Express.js  
- MongoDB with Mongoose
- Socket.IO for real-time communication
- CORS for cross-origin requests

### Frontend
- React 18
- Socket.IO Client
- Axios for HTTP requests
- Moment.js for date formatting
- CSS3 with Flexbox

### Deployment
- Vercel (configured for full-stack deployment)
- MongoDB Atlas (cloud database)

## 🔧 Installation & Setup

### Prerequisites
- Node.js (v16 or higher)
- MongoDB Atlas account
- Git

### Local Development

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd whatsapp-web-clone
   ```

2. **Install all dependencies:**
   ```bash
   npm run install-all
   ```

3. **Setup environment variables:**

   Backend (.env in server folder):
   ```
   PORT=5000
   MONGODB_URI=mongodb+srv://username:password@cluster0.mongodb.net/whatsapp?retryWrites=true&w=majority
   NODE_ENV=development
   CLIENT_URL=http://localhost:3000
   ```

   Frontend (.env in client folder):
   ```
   REACT_APP_SERVER_URL=http://localhost:5000
   REACT_APP_SOCKET_URL=http://localhost:5000
   ```

4. **Process sample webhook payloads:**
   ```bash
   npm run process-payloads
   ```

5. **Start development servers:**
   ```bash
   npm run dev
   ```

6. **Access the application:**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

## 🚀 Deployment

### Vercel Deployment

1. **Create Vercel account** and connect GitHub repository

2. **Set Environment Variables** in Vercel Dashboard:
   ```
   MONGODB_URI=your_mongodb_atlas_connection_string
   NODE_ENV=production
   ```

3. **Deploy:**
   ```bash
   npm i -g vercel
   vercel --prod
   ```

## 📁 Project Structure

```
whatsapp-web-clone/
├── server/                     # Backend Node.js application
│   ├── models/                # MongoDB schemas
│   │   ├── Message.js         # Message model
│   │   └── User.js            # User model
│   ├── routes/                # API routes
│   │   ├── messages.js        # Message routes
│   │   └── users.js           # User routes
│   ├── middleware/            # Custom middleware
│   ├── server.js              # Main server file
│   ├── processPayloads.js     # Webhook payload processor
│   └── package.json           # Server dependencies
├── client/                    # Frontend React application
│   ├── src/
│   │   ├── components/        # React components
│   │   │   ├── ChatInterface.js
│   │   │   ├── ConversationList.js
│   │   │   ├── ChatWindow.js
│   │   │   └── MessageBubble.js
│   │   ├── context/           # React Context
│   │   │   └── ChatContext.js
│   │   ├── styles/            # CSS files
│   │   │   ├── App.css
│   │   │   ├── ChatInterface.css
│   │   │   ├── ConversationList.css
│   │   │   ├── ChatWindow.css
│   │   │   └── MessageBubble.css
│   │   ├── App.js             # Main React component
│   │   └── index.js           # React entry point
│   ├── public/                # Static files
│   │   └── index.html
│   └── package.json           # Client dependencies
├── sample_payloads/           # Sample webhook JSON files
├── package.json               # Root package.json
├── vercel.json               # Vercel deployment config
├── README.md                 # This file
└── .gitignore               # Git ignore rules
```

## 🔗 API Endpoints

### Messages
- `GET /api/messages/conversations` - Get all conversations
- `GET /api/messages/chat/:wa_id` - Get messages for specific user
- `POST /api/messages/send` - Send a new message
- `PATCH /api/messages/:messageId/status` - Update message status

### Users
- `GET /api/users` - Get all users
- `GET /api/users/:wa_id` - Get specific user  
- `POST /api/users` - Create/update user

### Webhooks
- `POST /webhook` - Process WhatsApp webhook payloads

## 📱 WhatsApp Business API Integration

The application processes WhatsApp Business API webhook payloads with the following structure:

```json
{
  "object": "whatsapp_business_account",
  "entry": [
    {
      "id": "BUSINESS_ACCOUNT_ID",
      "changes": [
        {
          "value": {
            "messaging_product": "whatsapp",
            "metadata": {
              "display_phone_number": "PHONE_NUMBER",
              "phone_number_id": "PHONE_NUMBER_ID"
            },
            "contacts": [...],
            "messages": [...],
            "statuses": [...]
          },
          "field": "messages"
        }
      ]
    }
  ]
}
```

## 🎯 Task Completion Checklist

- ✅ **Task 1: Webhook Payload Processor**
  - MongoDB cluster integration
  - Payload processing script
  - Message insertion with proper schema
  - Status updates using id/meta_msg_id fields

- ✅ **Task 2: WhatsApp Web-Like Interface**
  - Responsive UI matching WhatsApp Web design
  - Conversation list grouped by wa_id
  - Message bubbles with timestamps
  - Status indicators (sent, delivered, read)
  - User info display
  - Mobile-friendly responsive design

- ✅ **Task 3: Send Message Demo**
  - WhatsApp-style input interface  
  - Real-time message display
  - Database persistence
  - No external message sending

- ✅ **Task 4: Deployment**
  - Vercel deployment configuration
  - Public URL accessibility
  - Environment variables setup

- ✅ **Bonus: Real-Time Interface**
  - Socket.IO WebSocket integration
  - Real-time message updates
  - Status update broadcasting

## 📊 Database Schema

### Messages Collection (processed_messages)
```javascript
{
  id: String (unique),           // WhatsApp message ID
  wa_id: String,                 // User's WhatsApp ID
  message_type: String,          // text, image, audio, video, document
  content: String,               // Message content
  timestamp: Date,               // Message timestamp
  status: String,                // sent, delivered, read, received
  is_from_me: Boolean,           // Message direction
  meta_msg_id: String,           // Alternative message ID
  media_url: String,             // URL for media messages
  media_id: String               // ID for media messages
}
```

### Users Collection
```javascript
{
  wa_id: String (unique),        // WhatsApp ID
  name: String,                  // User's name
  profile_name: String,          // Profile display name
  profile_picture: String,       // Profile picture URL
  last_seen: Date,               // Last activity
  is_online: Boolean             // Online status
}
```

## 📄 License

This project is licensed under the MIT License.
