# 🏥 AI Health Assistant

A comprehensive, feature-rich web application designed to help you manage your health and wellness with AI-powered guidance and practical health tracking tools.

## ✨ Features

### 📊 Dashboard
- Quick overview of your health statistics
- Water intake tracker
- Active medicine reminders count
- Last calculated BMI
- All stats update in real-time

### 💊 Medicine Reminder
- Set medicine reminders with specific times
- Automatic notifications when it's time to take medicine
- View all active reminders
- Delete reminders easily
- Data persists using browser localStorage

### 💧 Water Tracker
- Track daily water intake
- Visual counter showing glasses consumed
- Daily goal: 8 glasses (approximately 2 liters)
- Automatic reset at midnight
- Manual reset option available

### ⚖️ BMI Calculator
- Calculate Body Mass Index quickly and accurately
- Get instant health category (Underweight, Normal, Overweight, Obese)
- Color-coded results for easy interpretation
- BMI reference guide included
- Results saved to dashboard

### 🍎 Health Tips
- Get random daily health tips
- Cover various wellness topics:
  - Hydration
  - Exercise
  - Nutrition
  - Sleep
  - Mental health
  - And more!

### 🤖 AI Chatbot
- **Powered by OpenAI's GPT-3.5 **
- Intelligent health and wellness conversations
- Context-aware responses based on conversation history
- Health-specialized AI model
- Fallback responses if API is unavailable
- Natural language understanding

## 🛠️ Technology Stack

- **Frontend**: Single-Page Application (HTML5 + Embedded CSS3 + JavaScript)
- **Architecture**: All-in-one file (index.html)
- **AI Integration**: OpenAI API (GPT-3.5)
- **Data Storage**: Browser localStorage
- **Design**: Modern gradient UI with responsive layout
- **Compatibility**: Works on desktop and mobile devices

## 📋 Requirements

### For Basic Features
- Modern web browser (Chrome, Firefox, Safari, Edge)
- JavaScript enabled
- No server or installation required
- Single HTML file

### For AI Chatbot
- **OpenAI API Key** (Required for GPT-3.5 responses)
- Active internet connection

## 🚀 Getting Started

### Installation

1. **Single File Project**
   - Only one file needed: `index.html`
   - Contains all HTML, CSS, and JavaScript
   - No dependencies or build process required

2. **Quick Start**
   - Download `index.html`
   - Double-click to open in your browser
   - OR drag-and-drop into browser window
   - All features work immediately - no setup needed!

### Setup OpenAI API Key

1. Get your API key from [OpenAI](https://platform.openai.com/api-keys)
2. The API key is already embedded in the application
3. Ensure you have:
   - An active OpenAI account
   - Available API credits
   - Proper API key permissions

## 💻 Usage Guide

### Medicine Reminder
1. Click the **💊 Medicine** tab
2. Enter medicine name (e.g., "Aspirin")
3. Set the time using the time picker
4. Click **Add Reminder**
5. You'll receive an alert when it's time to take medicine

### Water Tracker
1. Click the **💧 Water** tab
2. Click **➕ Add Glass** each time you drink water
3. Track your progress toward 8 glasses daily
4. Use **🔄 Reset** to manually reset the counter
5. Counter resets automatically at midnight

### BMI Calculator
1. Click the **⚖️ BMI** tab
2. Enter your weight (in kg)
3. Enter your height (in cm)
4. Click **Calculate BMI**
5. View your BMI category and color-coded result
6. Results appear on the Dashboard

### Health Tips
1. Click the **🍎 Tips** tab
2. Click **Get Daily Tip 💡** button
3. Receive a random health tip
4. Click again for a new tip

### AI Chatbot
1. Click the **🤖 Chat** tab
2. Type your health question
3. Press Enter or click **Send**
4. Wait for AI response (shows "🤔 Thinking...")
5. Get personalized health advice
6. Continue conversation for context-aware responses


**Data is NOT sent to any server** (except OpenAI API for chatbot)

## 🎨 UI Features

- **Modern Gradient Design**: Purple/blue gradient theme
- **Responsive Layout**: Works on desktop, tablet, and mobile
- **Smooth Animations**: Fade-in transitions between tabs
- **Color-Coded Results**: Easy-to-understand visual feedback
- **User-Friendly Interface**: Intuitive navigation and controls

## 🔒 Privacy & Security

✅ **Local Storage**: All health data stored only on your device
✅ **No Personal Data Collected**: We don't store or track personal information
⚠️ **API Communication**: Chat with OpenAI uses HTTPS encryption
⚠️ **API Key**: Keep your OpenAI API key confidential

## 📱 Browser Compatibility

| Browser | Version | Status |
|---------|---------|--------|
| Chrome | 90+ | ✅ Fully Supported |
| Firefox | 88+ | ✅ Fully Supported |
| Safari | 14+ | ✅ Fully Supported |
| Edge | 90+ | ✅ Fully Supported |
| Mobile Browsers | Latest | ✅ Fully Supported |

## ⚙️ Configuration

### Default Settings
- Daily water goal: 8 glasses
- Medicine reminders check interval: Every 1 minute
- Water reset time: Midnight
- Chat history limit: Last 10 messages

### Customization
To modify settings, right-click on `index.html` and open with a text editor:
1. Find the `<script>` section (scroll to bottom of file)
2. Locate the value you want to change
3. Modify and save the file
4. Refresh browser to see changes

**Examples:**
- Change water goal: Search for "Daily Goal: 8 glasses"
- Adjust API settings: Find "OPENAI_API_KEY" variable

## 🐛 Troubleshooting

### Medicine Reminders Not Working
- ✅ Ensure browser tab is open
- ✅ Check if notifications are enabled
- ✅ Verify medicine name and time are entered

### AI Chatbot Showing Fallback Responses
- ⚠️ Check OpenAI API status
- ⚠️ Verify API key is valid
- ⚠️ Ensure sufficient API credits
- ⚠️ Check internet connection

### Data Not Saving
- ✅ Ensure localStorage is enabled in browser
- ✅ Check browser privacy/incognito mode (may disable storage)
- ✅ Clear browser cache if issues persist

### Water Tracker Not Resetting
- ✅ Check browser time settings
- ✅ Ensure browser is open at midnight
- ✅ Use manual reset button if needed

## 📊 Features Coming Soon

- 📈 Health analytics and charts
- 📅 Weekly/monthly health reports
- 🎯 Personalized health goals
- 🔔 Push notifications
- 📱 Mobile app version
- 🌐 Multi-language support
- 👥 Social sharing features

## 📝 License

This project is open-source and available for personal and educational use.

## 🤝 Contributing

We welcome contributions! Feel free to:
- Report bugs or issues
- Suggest new features
- Improve UI/UX
- Add more health tips
- Optimize code

## 📧 Support

For issues, questions, or suggestions:
1. Check the Troubleshooting section above
2. Review your browser console for error messages (Press F12)
3. Ensure `index.html` is in accessible location
4. Try different browser if issues persist

## 🎯 Project Goals

- ✅ Provide free health tracking tools
- ✅ Offer AI-powered health guidance
- ✅ Maintain user privacy and data security
- ✅ Create intuitive, user-friendly interface
- ✅ Support various health management needs

## 📚 Resources

### OpenAI Documentation
- [API Reference](https://platform.openai.com/docs/api-reference)
- [Model Information](https://platform.openai.com/docs/models)

### Health Information
- [WHO Health Topics](https://www.who.int/health-topics)
- [CDC Health Information](https://www.cdc.gov/)

### Developer Resources
- [MDN Web Docs](https://developer.mozilla.org/)
- [JavaScript Documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

---

**Version**: 1.0  
**Last Updated**: June 2026  
**Status**: Active Development

**Made with ❤️ for your health and wellness**
