# NMC - AI Image Generation Bot System

A flexible bot system for automatically generating images using AI tools like Flow and Grok.

## Features

- **Multiple AI Provider Support**: Integrate with Flow, Grok, and other image generation APIs
- **Automated Generation**: Trigger image generation through various channels (Discord, Telegram, direct API)
- **Batch Processing**: Generate multiple images with queue management
- **Customizable Prompts**: Template-based prompts with variable substitution
- **Rate Limiting**: Built-in throttling to respect API limits
- **Logging & Monitoring**: Comprehensive logging for debugging and monitoring

## Project Structure

```
nmc/
├── bots/                    # Bot implementations
│   ├── discord_bot.py      # Discord bot for image generation
│   ├── telegram_bot.py     # Telegram bot for image generation
│   └── webhook_bot.py      # Webhook-based trigger bot
├── services/               # AI service integrations
│   ├── image_service.py    # Base image generation service
│   ├── flow_provider.py    # Flow AI integration
│   ├── grok_provider.py    # Grok AI integration
│   └── queue_manager.py    # Job queue management
├── config/                 # Configuration files
│   ├── settings.py         # Application settings
│   └── providers.yaml      # Provider configurations
├── utils/                  # Utility functions
│   ├── logger.py          # Logging setup
│   ├── validators.py      # Input validation
│   └── templates.py       # Prompt templates
├── tests/                 # Unit tests
├── examples/              # Example usage
└── requirements.txt       # Python dependencies
```

## Installation

```bash
# Clone the repository
git clone https://github.com/nmcclasslancer-netizen/nmc.git
cd nmc

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Configuration

1. Copy `.env.example` to `.env`
2. Add your AI provider API keys:
   ```
   FLOW_API_KEY=your_flow_key
   GROK_API_KEY=your_grok_key
   DISCORD_TOKEN=your_discord_token
   TELEGRAM_TOKEN=your_telegram_token
   ```

## Usage

### Discord Bot
```bash
python -m bots.discord_bot
```

### Telegram Bot
```bash
python -m bots.telegram_bot
```

### Direct API
```python
from services.image_service import ImageGenerationService

service = ImageGenerationService()
image_url = await service.generate_image(
    prompt="A beautiful sunset over mountains",
    provider="flow"
)
```

## API Providers

### Flow
- **API Endpoint**: https://api.flow.ai/generate
- **Authentication**: API Key
- **Supported Models**: flow-v1, flow-v2

### Grok
- **API Endpoint**: https://api.grok.ai/generate
- **Authentication**: Bearer Token
- **Supported Models**: grok-v1, grok-vision

## Development

### Running Tests
```bash
pytest tests/ -v
```

### Code Style
```bash
black .
flake8 .
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - see LICENSE file for details

## Support

For issues and questions, please create a GitHub issue or contact the maintainers.
