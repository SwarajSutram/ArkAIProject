# Multi-Calendar Meeting Scheduler

A Python application that can analyze multiple Google Calendars and propose optimal meeting times that work for all parties involved.

## Features

- **Multi-Calendar Analysis**: Fetch and analyze multiple calendars simultaneously
- **Smart Scheduling**: Find common free time slots across all parties
- **Preference-Based Scoring**: Optimize meeting times based on preferred hours and constraints
- **Flexible Configuration**: Customize working hours, meeting durations, and preferences
- **Multiple Interfaces**: Use as a Python library, command-line tool, or interactive application

## Setup

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Google Calendar API Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Enable the Google Calendar API
4. Go to "Credentials" and create OAuth 2.0 Client ID
5. Download the credentials file and save it as `credentials.json` in this directory

### 3. First Run Authentication

On first run, the application will:
1. Open a browser window for Google OAuth authentication
2. Ask you to authorize the application
3. Save the authentication token for future use

## Usage

### Command Line Interface

Find meeting times for multiple parties:

```bash
python cli_scheduler.py --parties Alice Bob Charlie --duration 90
```

With custom date range:

```bash
python cli_scheduler.py --parties Alice Bob --start-date 2024-01-15 --end-date 2024-01-20
```

With custom working hours:

```bash
python cli_scheduler.py --parties Alice Bob --working-hours 8 16
```

### Python Library

```python
from advanced_scheduler import AdvancedCalendarScheduler

# Initialize scheduler
scheduler = AdvancedCalendarScheduler()

# Add parties
scheduler.add_party('Alice', 'alice@example.com', (9, 17))
scheduler.add_party('Bob', 'bob@example.com', (8, 16))

# Find meeting times
suggestions = scheduler.find_optimal_meeting_times(
    ['Alice', 'Bob'],
    '2024-01-15',
    '2024-01-20',
    meeting_duration=60
)

for suggestion in suggestions:
    print(f"Meeting: {suggestion['start_time']} - {suggestion['end_time']}")
```

### Interactive Mode

Run the main application for an interactive experience:

```bash
python advanced_scheduler.py
```

## Configuration

Edit `config.py` to customize:

- **Working Hours**: Default working hours for parties
- **Meeting Preferences**: Preferred meeting times and durations
- **Party Calendars**: Pre-configured calendar IDs
- **Scoring Weights**: How meeting times are ranked

## How It Works

1. **Calendar Fetching**: Retrieves events from all specified calendars
2. **Free Slot Detection**: Identifies available time slots in each calendar
3. **Intersection Analysis**: Finds common free time across all calendars
4. **Scoring & Ranking**: Scores slots based on preferences and constraints
5. **Meeting Proposals**: Suggests optimal meeting times with details

## Advanced Features

- **Buffer Times**: Automatically adds buffer time around existing meetings
- **Working Hours**: Respects individual working hour preferences
- **Slot Scoring**: Ranks time slots based on multiple factors
- **Flexible Duration**: Supports various meeting durations
- **Timezone Support**: Handles different timezone considerations

## File Structure

```
├── calendar_scheduler.py      # Basic calendar scheduler
├── advanced_scheduler.py      # Enhanced scheduler with party management
├── cli_scheduler.py          # Command-line interface
├── config.py                 # Configuration and constants
├── requirements.txt          # Python dependencies
└── README.md                # This file
```

## Troubleshooting

### Common Issues

1. **Credentials Error**: Ensure `credentials.json` is in the project directory
2. **Authentication Error**: Delete `token.json` and re-authenticate
3. **Calendar Access**: Verify the calendar IDs are correct and accessible
4. **API Quotas**: Check Google Calendar API usage limits

### Debug Mode

Enable debug output by modifying the scheduler classes to include more logging.

## Contributing

Feel free to submit issues, feature requests, or pull requests to improve the scheduler.

## License

This project is open source and available under the MIT License. 