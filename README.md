# 📧 Daily Morning Briefing - n8n Automation

An automated daily morning briefing system that delivers weather forecasts and tech news directly to your email every morning at 7 AM. Built with n8n workflow automation.

## ✨ Features

- 🌤️ **Weather Updates**: Real-time weather data for Hyderabad, India
- 📱 **Tech News**: Latest technology news from multiple sources
- 🤖 **AI-Powered Formatting**: Uses OpenRouter AI to create beautiful, concise summaries
- 📧 **Email Delivery**: Professionally formatted HTML emails via Gmail
- ⏰ **Automated Schedule**: Runs daily at 7 AM (customizable)
- 🎨 **Bullet Point Formatting**: Clean, easy-to-read news presentation

## 📸 Screenshot

The workflow delivers a beautiful HTML-formatted email with:
- Current weather conditions with temperature and precipitation
- Tech news presented as bullet points
- Clean, professional design with emojis for visual appeal

## 🛠️ Tech Stack

- **n8n**: Workflow automation platform
- **OpenRouter API**: AI-powered content summarization (Llama 3.2)
- **Open-Meteo API**: Free weather data
- **NewsAPI**: Technology news aggregation
- **Gmail API**: Email delivery

## 📋 Prerequisites

Before you begin, ensure you have:

1. **n8n installed** (self-hosted or cloud)
2. **OpenRouter API Key** - Get free credits at [openrouter.ai](https://openrouter.ai/)
3. **NewsAPI Key** - Free tier available at [newsapi.org](https://newsapi.org/)
4. **Gmail Account** with OAuth2 configured in n8n

## 🚀 Installation

### Step 1: Clone or Download

Download the `Daily_Morning_Briefing_Clean.json` workflow file.

### Step 2: Import to n8n

1. Open your n8n instance
2. Click on **"Workflows"** in the sidebar
3. Click **"Import from File"**
4. Select the downloaded JSON file
5. The workflow will be imported

### Step 3: Configure API Keys

#### OpenRouter API Key
1. Go to [openrouter.ai](https://openrouter.ai/)
2. Sign up and navigate to **Keys**
3. Create a new API key
4. In the workflow, open the **"Code in JavaScript"** node
5. Replace `YOUR_OPENROUTER_API_KEY_HERE` with your actual key

#### NewsAPI Key
1. Get your free API key from [newsapi.org](https://newsapi.org/)
2. Open the **"Get Tech News"** node
3. Replace `YOUR_NEWSAPI_KEY_HERE` with your actual key

#### Gmail OAuth2
1. In n8n, go to **Credentials**
2. Add new **Gmail OAuth2** credential
3. Follow the OAuth flow to authenticate
4. Select this credential in the **"Send Email"** node

### Step 4: Customize Settings

#### Update Email Address
In the **"Send Email"** node:
- Change `your-email@gmail.com` to your actual email address

#### Change Location (Optional)
In the **"Get Weather Data"** node:
- Update latitude and longitude for your city
- Update timezone parameter
- Current settings: Hyderabad, India (17.6146, 78.0833)

#### Adjust Schedule (Optional)
In the **"Daily 7 AM Trigger"** node:
- Default: `0 7 * * *` (7 AM daily)
- Change cron expression for different times
- Examples:
  - `0 8 * * *` - 8 AM daily
  - `0 6 * * 1-5` - 6 AM weekdays only

### Step 5: Test the Workflow

1. Click **"Execute Workflow"** to test
2. Check each node for successful execution
3. Verify email delivery

### Step 6: Activate

1. Toggle the workflow to **"Active"**
2. The workflow will now run automatically at the scheduled time

## 📁 Workflow Structure

```
Daily 7 AM Trigger
    ├── Get Weather Data → Format Weather
    ├── Get Tech News → Format Tech News
    └── Merge All Data
         └── Code in JavaScript (AI Summarization)
              └── Format Final Message
                   └── Send Email
```

## 🔧 Customization Options

### Change News Topics
In **"Get Tech News"** node, modify the query parameter:
```
?q=technology  // Change to: ai, crypto, science, etc.
```

### Add More News Sources
Duplicate the "Get Tech News" node and:
1. Change the API endpoint or query
2. Add a new "Format" node
3. Connect to "Merge All Data" node

### Modify Email Template
In **"Format Final Message"** node:
- Customize HTML styles
- Change colors, fonts, layout
- Add your company logo

### Use Different AI Model
In **"Code in JavaScript"** node, change the model:
```javascript
model: 'meta-llama/llama-3.2-3b-instruct:free'
// Try: 'google/gemini-flash-1.5', 'mistralai/mistral-7b-instruct:free'
```

## 🐛 Troubleshooting

### Rate Limiting Issues (429 Error)
**Problem**: OpenRouter free tier has rate limits  
**Solution**:
- Wait 5-10 minutes between tests
- Upgrade to paid tier
- Use a different free model

### Email Not Sending
**Problem**: Gmail authentication fails  
**Solution**:
- Re-authenticate Gmail OAuth2
- Check Gmail API is enabled
- Verify credential is selected in node

### Weather Data Not Loading
**Problem**: Open-Meteo API timeout  
**Solution**:
- Check your internet connection
- Verify coordinates are correct
- API is free and doesn't require a key

### Tech News Empty
**Problem**: NewsAPI not returning results  
**Solution**:
- Verify API key is correct
- Check if free tier quota is exhausted (100 requests/day)
- Try different search query

## 📊 API Usage & Limits

| Service | Free Tier Limit | Cost |
|---------|----------------|------|
| Open-Meteo | Unlimited | Free |
| NewsAPI | 100 requests/day | Free |
| OpenRouter | Varies by model | Pay-per-use |
| Gmail API | 1 billion quota units/day | Free |

## 🔒 Security Notes

- **Never commit API keys** to public repositories
- Store credentials in n8n's credential system
- Use environment variables for sensitive data
- Regularly rotate API keys

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 💡 Ideas for Enhancement

- [ ] Add stock market updates
- [ ] Include calendar events from Google Calendar
- [ ] Add Reddit trending topics
- [ ] Include cryptocurrency prices
- [ ] Add personalized reminders
- [ ] Support multiple email recipients
- [ ] Add WhatsApp/Telegram delivery option
- [ ] Create weekly summary version
- [ ] Add sports scores
- [ ] Include traffic/commute information

## 🌟 Acknowledgments

- [n8n](https://n8n.io/) - Workflow automation platform
- [OpenRouter](https://openrouter.ai/) - AI model aggregator
- [Open-Meteo](https://open-meteo.com/) - Free weather API
- [NewsAPI](https://newsapi.org/) - News aggregation service

## 📧 Contact

For questions or support, please open an issue on GitHub.

## ⭐ Show Your Support

If this project helped you, please give it a ⭐ on GitHub!

---

Made with ❤️ using n8n automation
