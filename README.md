# LiveKit Voice Agent - Complete Setup Guide

A LiveKit-powered voice AI agent that enables natural voice conversations with low latency and real-time interaction.

---

## 📋 Table of Contents
1. [Prerequisites](#prerequisites)
2. [Step 1: Install UV Package Manager](#step-1-install-uv-package-manager)
3. [Step 2: Install Project Dependencies](#step-2-install-project-dependencies)
4. [Step 3: Set Up API Keys](#step-3-set-up-api-keys)
5. [Step 4: Download Model Files](#step-4-download-model-files)
6. [Step 5: Run the Agent](#step-5-run-the-agent)
7. [Understanding Project Files](#understanding-project-files)
8. [Troubleshooting](#troubleshooting)
9. [Advanced Usage](#advanced-usage)

---

## Prerequisites

Before you begin, make sure you have:

- **Windows 10 or later** (or macOS/Linux)
- **Python 3.9 or later** installed
- **PowerShell** (comes pre-installed on Windows)
- **API Keys** from:
  - [OpenAI](https://platform.openai.com/api-keys) - for the AI brain and voice
  - [Deepgram](https://console.deepgram.com/) - for speech recognition

---

## Step 1: Install UV Package Manager

UV is a fast Python package manager that makes installation and dependency management easier.

### 1.1 Open PowerShell

Press `Win + X` and select **"Windows PowerShell"** or **"Terminal"**

### 1.2 Install UV

Copy and paste this command into PowerShell and press Enter:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Wait for the installation to complete. You should see a success message.

### 1.3 Verify UV Installation

Close and reopen PowerShell, then run:

```powershell
uv --version
```

✅ You should see something like: `uv 0.x.x` (any version number means it's installed correctly)

❌ If you get an error, try:
- Restarting PowerShell
- Restarting your computer
- Running the install command again

---

## Step 2: Install Project Dependencies

### 2.1 Navigate to the Project Folder

Open PowerShell and navigate to the project directory:

```powershell
cd C:\Users\ahmad\OneDrive\Desktop\Natq
```

💡 **Tip:** You can also right-click the folder in Windows Explorer and select "Open in Terminal"

### 2.2 Install Dependencies

Run this command to install all required Python packages:

```powershell
uv sync
```

This will:
- Read the `pyproject.toml` file
- Download all necessary packages
- Set up a virtual environment
- Install LiveKit, OpenAI, Deepgram, and other dependencies

⏱️ This may take 1-3 minutes depending on your internet speed.

---

## Step 3: Set Up API Keys

### 3.1 Get Your API Keys

1. **OpenAI API Key:**
   - Go to https://platform.openai.com/api-keys
   - Sign up or log in
   - Click "Create new secret key"
   - Copy the key (starts with `sk-...`)

2. **Deepgram API Key:**
   - Go to https://console.deepgram.com/
   - Sign up or log in
   - Navigate to "API Keys"
   - Copy your API key

### 3.2 Create Environment File

In the project folder (`C:\Users\ahmad\OneDrive\Desktop\Natq`), create a new file called `.env`

You can do this by:
- Right-click in the folder → New → Text Document
- Name it `.env` (delete the `.txt` extension)

Or use PowerShell:

```powershell
New-Item -Path .env -ItemType File
```

### 3.3 Add Your API Keys

Open the `.env` file in Notepad and add your keys:

```
OPENAI_API_KEY=sk-your-openai-key-here
DEEPGRAM_API_KEY=your-deepgram-key-here
```

⚠️ **Important:**
- Replace the example values with your actual API keys
- Don't add spaces around the `=` sign
- Don't share this file with anyone
- Make sure there's no extra whitespace

Save and close the file.

---

## Step 4: Download Model Files

Before running the agent for the first time, you need to download required AI model files.

Run this command in PowerShell:

```powershell
uv run python livekit_basic_agent.py download-files
```

This downloads:
- **Silero VAD** - Detects when you're speaking
- **Turn Detector Models** - Manages conversation flow

⏱️ This may take 2-5 minutes depending on your internet speed.

✅ You only need to do this once!

---

## Step 5: Run the Agent

Now you're ready to run the voice agent!

### 5.1 Console Mode (Recommended for Testing)

This mode lets you test the agent using your computer's microphone and speakers:

```powershell
uv run python livekit_basic_agent.py console
```

**What happens:**
1. The agent starts listening
2. Speak into your microphone
3. The AI will respond through your speakers
4. Have a natural conversation!

**To exit:** Press `Ctrl + C`

### 5.2 Other Running Modes

**Development Mode** (requires LiveKit server):
```powershell
uv run python livekit_basic_agent.py dev
```

**Production Mode** (for deployment):
```powershell
uv run python livekit_basic_agent.py start
```

---

## Understanding Project Files

Here's what each file in the directory does:

### 📄 `livekit_basic_agent.py`
**What it is:** The main Python script that runs your voice AI agent.

**What it does:**
- Connects to speech recognition (Deepgram) to understand what you say
- Sends your speech to OpenAI's GPT model to generate intelligent responses
- Converts the AI's text response back to speech using OpenAI's voice
- Manages the conversation flow and voice detection
- Includes built-in tools (like getting the current date and time)

**When you use it:** This is the file you run to start the voice agent.

---

### 📄 `pyproject.toml`
**What it is:** A configuration file that defines your project and its dependencies.

**What it does:**
- Lists all Python packages needed (LiveKit, OpenAI, Deepgram, etc.)
- Specifies the minimum Python version (3.9+)
- Defines optional dependencies for different providers
- Configures development tools (testing, formatting, linting)
- Contains project metadata (name, version, description)

**When you use it:** UV automatically reads this file when you run `uv sync` to install dependencies.

---

### 📄 `uv.lock`
**What it is:** A lock file created by UV package manager.

**What it does:**
- Records the exact versions of all installed packages
- Ensures everyone gets the same package versions
- Makes installations reproducible across different computers
- Speeds up future installations

**When you use it:** You don't directly use this file - UV manages it automatically. Don't delete or edit it!

---

### 📄 `README.md`
**What it is:** This documentation file you're reading right now!

**What it does:**
- Provides step-by-step setup instructions
- Explains how to use the voice agent
- Documents all features and configuration options
- Helps troubleshoot common issues

**When you use it:** Whenever you need help or want to understand the project better.

---

### 📄 `.env` (you create this)
**What it is:** A secret environment file containing your API keys.

**What it does:**
- Stores sensitive information like API keys
- Keeps your credentials separate from code
- Prevents accidental sharing of secrets

**When you use it:** The agent automatically reads this file when it starts to get your API keys.

⚠️ **Important:** Never commit this file to Git or share it publicly!

---

## 🎯 Features

### What Can This Agent Do?

- 🎤 **Natural Voice Conversations** - Talk to AI like you would to a person
- ⚡ **Low Latency** - Fast responses with minimal delay
- 🔄 **Interruption Handling** - Can interrupt and be interrupted naturally
- 🛠️ **Built-in Tools** - Can check the current time and date
- 🌍 **Extensible** - Easy to add more tools and capabilities

### Voice Pipeline Components

**How it works:**
1. **Speech-to-Text (STT):** Deepgram Nova-2 - Converts your voice to text
2. **Large Language Model (LLM):** OpenAI GPT-4.1-mini - Thinks and generates responses
3. **Text-to-Speech (TTS):** OpenAI Echo - Converts AI responses to voice
4. **Voice Activity Detection (VAD):** Silero - Detects when you start/stop speaking
5. **Turn Detection:** Manages natural conversation flow

---

## Troubleshooting

### Problem: UV command not found

**Solution:**
1. Restart PowerShell
2. Restart your computer
3. Reinstall UV using the command from Step 1
4. Make sure you closed and reopened PowerShell after installation

---

### Problem: Python version error

**Solution:**
Check your Python version:
```powershell
python --version
```
You need Python 3.9 or later. If yours is older:
- Download the latest Python from https://www.python.org/downloads/
- During installation, check "Add Python to PATH"

---

### Problem: API Key errors

**Solution:**
1. Double-check your `.env` file has correct API keys
2. Make sure there's no spaces around the `=` sign
3. Verify your API keys are active at OpenAI and Deepgram
4. Check you have sufficient credits/quota

---

### Problem: Audio not working in console mode

**Solution:**
1. Check Windows audio permissions:
   - Settings → Privacy → Microphone → Allow apps to access
   - Settings → Privacy → Microphone → Allow desktop apps
2. Test your microphone in Windows Sound settings
3. Make sure your default audio devices are correct
4. Try different microphone/speaker if available

---

### Problem: Model download fails

**Solution:**
1. Check your internet connection
2. Try running the download command again:
   ```powershell
   uv run python livekit_basic_agent.py download-files
   ```
3. If it keeps failing, check if you have disk space available

---

### Problem: Agent not responding

**Solution:**
1. Check API keys are correctly set in `.env`
2. Verify you have API credits with OpenAI and Deepgram
3. Check your internet connection
4. Look at the console output for error messages
5. Try speaking louder or closer to the microphone

---

## Advanced Usage

### Adding Custom Tools

You can extend the agent with custom functions. Edit `livekit_basic_agent.py` and add:

```python
from livekit.agents import function_tool, RunContext

@function_tool
async def get_weather(self, context: RunContext, city: str) -> str:
    """Get weather for a city."""
    # Your weather API logic here
    return f"The weather in {city} is sunny"
```

### Using Different Voice Providers

Install additional providers:

```powershell
# Cartesia - Fastest TTS
uv add livekit-plugins-cartesia

# ElevenLabs - Highest quality voices
uv add livekit-plugins-elevenlabs

# Anthropic Claude - Alternative LLM
uv add livekit-plugins-anthropic
```

### Environment Variables Reference

| Variable | Required | Description |
|----------|----------|-------------|
| `OPENAI_API_KEY` | ✅ Yes | Your OpenAI API key for LLM and TTS |
| `DEEPGRAM_API_KEY` | ✅ Yes | Your Deepgram API key for speech recognition |
| `LIVEKIT_URL` | ❌ No | LiveKit server URL (for cloud deployment) |
| `LIVEKIT_API_KEY` | ❌ No | LiveKit API key (for cloud deployment) |
| `LIVEKIT_API_SECRET` | ❌ No | LiveKit API secret (for cloud deployment) |
| `LOG_LEVEL` | ❌ No | Logging level: DEBUG, INFO, WARNING, ERROR |

---

## 🚀 Next Steps

Once you have the basic agent working:

1. **Try conversation examples:**
   - "What time is it?"
   - "Tell me a joke"
   - "Explain quantum physics simply"

2. **Customize the agent:**
   - Change the AI's personality in the code
   - Add your own tools and functions
   - Adjust voice settings

3. **Deploy to production:**
   - Set up LiveKit Cloud account
   - Deploy agent for real-world use
   - Add telephony integration for phone calls

---

## 📚 Resources

- [LiveKit Documentation](https://docs.livekit.io/)
- [LiveKit Agents Framework](https://docs.livekit.io/agents/)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Deepgram Documentation](https://developers.deepgram.com/)
- [UV Package Manager](https://docs.astral.sh/uv/)

---

## 💡 Tips for Best Results

1. **Use a good microphone** - Better audio = better recognition
2. **Speak clearly** - Normal conversational pace works best
3. **Minimize background noise** - Quiet environment improves accuracy
4. **Wait for responses** - Give the AI time to process and respond
5. **Start simple** - Test with basic questions before complex conversations

---

## 🆘 Need Help?

If you run into issues:
1. Read the error messages carefully
2. Check the Troubleshooting section above
3. Verify all prerequisites are met
4. Make sure API keys are correct and have credits
5. Check the LiveKit documentation for advanced topics

---

## 📝 Quick Reference Commands

```powershell
# Check UV version
uv --version

# Install dependencies
uv sync

# Download model files (first time only)
uv run python livekit_basic_agent.py download-files

# Run the agent
uv run python livekit_basic_agent.py console

# Add new packages
uv add package-name

# Update dependencies
uv sync --upgrade
```

---

**Happy Coding! 🎉** Your voice AI agent is ready to have conversations with you!