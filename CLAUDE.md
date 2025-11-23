# CLAUDE.md - Bitcoin Insights Hub

## Project Overview

**Bitcoin Insights Hub** is an advanced cryptocurrency market analysis platform that combines technical analysis, sentiment analysis, and AI-powered insights to provide comprehensive Bitcoin market intelligence.

### Key Features
- Real-time Bitcoin price tracking with technical indicators
- Multi-dimensional market analysis (Technical 60%, Sentiment 40%)
- AI-powered market insights using Google Gemini 2.0
- Support/resistance level identification
- News sentiment analysis
- Futures trading calculator
- Interactive Streamlit dashboard

### Technology Stack
- **Frontend**: Streamlit (Python web framework)
- **Backend**: Python 3.x
- **Database**: SQLite
- **Data Sources**: yfinance, CoinGecko, CryptoCompare
- **AI/ML**: Google Gemini API, TextBlob, scipy
- **Visualization**: Plotly

---

## Architecture and Structure

### Project Layout
```
BITCOIN-PREDICTION-/
├── app.py                              # Main Streamlit application (1637 lines)
├── __init__.py                         # Package initialization
├── database.py                         # Database operations (320 lines)
├── data_collector.py                   # Market data fetching (32 lines)
├── bitcoin_information_collector.py    # Bitcoin metadata collector (89 lines)
├── market_predictor.py                 # AI-powered market prediction (632 lines)
├── market_analyzer.py                  # Historical pattern analysis (233 lines)
├── technical_indicators.py             # Technical indicator calculations (234 lines)
├── futures_calculator.py               # Futures trading calculator (229 lines)
├── bitcoin_analysis.db                 # SQLite database
└── README.md                           # Project documentation
```

### Architecture Pattern
- **Singleton Pattern**: Database class uses singleton to ensure single connection
- **Modular Design**: Separate modules for data collection, analysis, prediction, and UI
- **Session State Management**: Streamlit session state for caching and performance
- **Caching Strategy**: @st.cache_data decorators for API calls (60s TTL)

---

## Core Components

### 1. Main Application (app.py)

**Purpose**: Streamlit web interface orchestrating all components

**Key Functions**:
- `main()` - Entry point, handles tab navigation and data flow
- `display_market_overview()` - Shows combined technical/sentiment analysis
- `display_news_analysis()` - Renders news with sentiment scores
- `create_price_chart()` - Candlestick charts with Bollinger Bands
- `create_technical_indicators_chart()` - RSI, MACD, Stochastic, OBV
- `display_technical_levels()` - Support/resistance visualization
- `parse_llm_analysis()` - Formats AI-generated market analysis

**Tab Structure**:
1. Price Data - Candlestick charts and indicators
2. Technical Analysis - Support/resistance, technical scores
3. News Analysis - Sentiment-scored news items
4. Market Overview - Combined analysis with AI insights
5. Futures Calculator - Position sizing and risk calculator

### 2. Data Collection (data_collector.py)

**Purpose**: Fetch Bitcoin price data and crypto news

**Methods**:
- `get_bitcoin_data(period, interval)` - Fetches OHLCV data via yfinance
- `get_crypto_news()` - Retrieves latest 5 news items from CryptoCompare

**Data Sources**:
- Price: yfinance (BTC-USD ticker)
- News: CryptoCompare API (https://min-api.cryptocompare.com/data/v2/news/)

### 3. Bitcoin Information Collector (bitcoin_information_collector.py)

**Purpose**: Fetch real-time Bitcoin metadata from CoinGecko

**Features**:
- Retry logic with exponential backoff (3 retries, 2s/4s/8s delays)
- Rate limit handling (429 status codes)
- Streamlit caching (@st.cache_data, 60s TTL)

**Data Retrieved**:
- Market cap rank and value
- 24h trading volume
- Circulating supply
- Price changes (24h, 7d, 30d)

### 4. Market Predictor (market_predictor.py)

**Purpose**: AI-powered market analysis and prediction

**Key Components**:

#### Gemini AI Integration
- Model: `gemini-2.0-flash-thinking-exp-1219`
- Temperature: 1.0, Top-p: 0.95, Max tokens: 8192
- Requires: `GOOGLE_API_KEY` environment variable

#### Analysis Methods
- `predict_next_price_range()` - Main analysis orchestrator
- `identify_support_resistance()` - Dynamic S/R level detection using scipy.find_peaks
- `analyze_market_sentiment()` - News sentiment with TextBlob
- `calculate_technical_score()` - RSI, MA, volume-based scoring
- `get_market_analysis()` - Generates detailed AI analysis

#### Sentiment Analysis
```python
# Scoring formula
sentiment_score = (base_sentiment + keyword_adjustments * time_weight)
final_score = min(max((avg_sentiment + 1) / 2, 0), 1)  # 0-1 scale

# Bullish keywords: surge, rally, adoption, growth
# Bearish keywords: crash, ban, regulation, decline
```

#### Support/Resistance Detection
- Uses scipy.signal.find_peaks with 20-period window
- Volume profile analysis for significance
- Requires 3+ level tests for validation
- Filters levels by 2% proximity threshold

### 5. Technical Indicators (technical_indicators.py)

**Purpose**: Calculate comprehensive technical indicators

**Indicators Implemented**:
- **RSI** (14-period): Relative Strength Index
- **MACD** (12/26/9): Moving Average Convergence Divergence
- **Bollinger Bands** (20-period, 2σ): Price envelope
- **Stochastic Oscillator** (14/3): %K and %D lines
- **ATR** (14-period): Average True Range
- **OBV**: On-Balance Volume
- **Ichimoku Cloud**: Full Ichimoku suite (Tenkan, Kijun, Senkou A/B, Chikou)
- **Fibonacci Levels**: Retracement levels (23.6%, 38.2%, 50%, 61.8%)

**Signal Generation**:
```python
signals = {
    'RSI': 'Oversold' (<30) | 'Overbought' (>70) | 'Neutral',
    'MACD': 'Bullish' | 'Bearish',
    'BB': 'Overbought' | 'Oversold' | 'Neutral',
    'Stochastic': 'Oversold' | 'Overbought' | 'Neutral'
}
```

### 6. Database (database.py)

**Purpose**: SQLite persistence layer with singleton pattern

**Schema**:

```sql
-- Price data
CREATE TABLE price_data (
    timestamp DATETIME PRIMARY KEY,
    open REAL, high REAL, low REAL, close REAL, volume REAL
);

-- Technical indicators
CREATE TABLE technical_indicators (
    timestamp DATETIME PRIMARY KEY,
    rsi REAL, macd REAL, signal_line REAL,
    FOREIGN KEY (timestamp) REFERENCES price_data(timestamp)
);

-- Advanced indicators
CREATE TABLE advanced_indicators (
    timestamp DATETIME PRIMARY KEY,
    bb_upper REAL, bb_middle REAL, bb_lower REAL,
    stoch_k REAL, stoch_d REAL, atr REAL, obv REAL,
    ichimoku_tenkan REAL, ichimoku_kijun REAL,
    ichimoku_senkou_a REAL, ichimoku_senkou_b REAL,
    FOREIGN KEY (timestamp) REFERENCES price_data(timestamp)
);

-- News sentiment
CREATE TABLE news_sentiment (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp DATETIME,
    title TEXT, content TEXT,
    sentiment_label TEXT,
    sentiment_score REAL
);

-- Price predictions
CREATE TABLE price_predictions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp DATETIME,
    predictions TEXT,
    confidence_score REAL,
    technical_score REAL,
    pattern_score REAL,
    sentiment_score REAL,
    support_levels TEXT,
    resistance_levels TEXT,
    analysis TEXT
);
```

**Key Methods**:
- `save_price_data()` - Store OHLCV data
- `save_technical_indicators()` - Store indicator values
- `save_news_sentiment()` - Store news with sentiment
- `save_prediction()` - Store analysis results
- `cleanup_old_data(days)` - Remove data older than N days

### 7. Market Analyzer (market_analyzer.py)

**Purpose**: Historical pattern analysis and correlation

**Analysis Features**:
- Trend identification (short/medium/long-term EMAs)
- Volatility calculation (annualized)
- Momentum indicators (RSI, price momentum)
- Volume trend analysis
- News-price correlation

**Trend Strength Formula**:
```python
trend_strength = sum(bullish_signals) / total_signals
# Range: -1 (strong downtrend) to +1 (strong uptrend)
```

### 8. Futures Calculator (futures_calculator.py)

**Purpose**: Calculate futures trading outcomes and risk

**Calculations**:
- Position size: `(USDT * leverage) / entry_price`
- Long PnL: `(exit_price - entry_price) * position_size`
- Short PnL: `(entry_price - exit_price) * position_size`
- ROI: `(PnL / USDT_amount) * 100`
- Liquidation price:
  - Long: `entry_price * (1 - 1/leverage)`
  - Short: `entry_price * (1 + 1/leverage)`

**Risk Warnings**:
- Alert if <10% to liquidation
- Warning if max loss > investment amount

---

## Development Workflows

### Adding New Technical Indicators

1. **Add calculation method to `technical_indicators.py`**:
```python
@staticmethod
def calculate_new_indicator(df: pd.DataFrame, period: int = 14) -> pd.DataFrame:
    """Calculate new indicator"""
    df['NEW_INDICATOR'] = df['Close'].rolling(window=period).mean()
    return df
```

2. **Update `calculate_all()` method**:
```python
df = TechnicalIndicators.calculate_new_indicator(df)
```

3. **Update database schema in `database.py`**:
```python
cursor.execute('''
    ALTER TABLE advanced_indicators
    ADD COLUMN new_indicator REAL
''')
```

4. **Add visualization to `app.py`**:
```python
fig.add_trace(
    go.Scatter(x=data.index, y=data['NEW_INDICATOR'], name='New Indicator')
)
```

### Modifying AI Analysis Prompts

**Location**: `market_predictor.py` → `get_market_analysis()` method

**Prompt Structure**:
```python
prompt = f"""As a senior cryptocurrency market analyst, provide analysis:

Market Overview:
- Current Price: ${context['current_price']:,.2f}
- RSI: {context['rsi']:.1f}
...

Provide analysis in these sections:
1. Market Structure Analysis
2. Technical Analysis
3. Risk Assessment
4. Market Sentiment Analysis
"""
```

**Customization Tips**:
- Adjust temperature (0.0-2.0) for response creativity
- Modify sections for different analysis focuses
- Add market context variables as needed

### Adding New Data Sources

1. **Create new collector class**:
```python
class NewDataCollector:
    def __init__(self):
        self.api_url = "https://api.example.com"

    def fetch_data(self):
        response = requests.get(self.api_url)
        return response.json()
```

2. **Add caching for performance**:
```python
@st.cache_data(ttl=300)  # 5 minute cache
def fetch_cached_data():
    collector = NewDataCollector()
    return collector.fetch_data()
```

3. **Integrate into main app**:
```python
new_data = fetch_cached_data()
# Process and display data
```

### Styling and UI Customization

**CSS Customization** in `app.py`:
```python
st.markdown("""
    <style>
    .custom-class {
        background-color: rgba(17, 25, 40, 0.75);
        border: 1px solid rgba(56, 189, 248, 0.2);
        border-radius: 8px;
        padding: 1.5rem;
    }
    </style>
""", unsafe_allow_html=True)
```

**Key Color Palette**:
- Primary: `#38BDF8` (Sky blue)
- Success: `#22C55E` (Green)
- Error: `#EF4444` (Red)
- Background: `rgba(17, 25, 40, 0.75)`
- Text: `#E2E8F0`, `#CBD5E1`

---

## Coding Conventions

### Python Style
- **PEP 8 compliance**: Follow Python style guide
- **Type hints**: Use typing module for function signatures
- **Docstrings**: Required for all public methods
```python
def method_name(param: Type) -> ReturnType:
    """Brief description.

    Args:
        param: Parameter description

    Returns:
        Return value description
    """
```

### Error Handling
```python
try:
    # Operation
    result = risky_operation()
except SpecificException as e:
    logger.error(f"Operation failed: {e}")
    return fallback_value
finally:
    # Cleanup
    connection.close()
```

### Naming Conventions
- **Classes**: `PascalCase` (e.g., `MarketPredictor`)
- **Functions/Methods**: `snake_case` (e.g., `get_bitcoin_data`)
- **Constants**: `UPPER_SNAKE_CASE` (e.g., `API_BASE_URL`)
- **Private methods**: `_leading_underscore` (e.g., `_calculate_score`)

### Session State Management
```python
# Initialize in app.py
if 'variable_name' not in st.session_state:
    st.session_state.variable_name = default_value

# Access
value = st.session_state.variable_name

# Update
st.session_state.variable_name = new_value
```

### Caching Strategy
```python
# Data caching (for API calls)
@st.cache_data(ttl=60)
def fetch_data():
    return expensive_operation()

# Resource caching (for objects)
@st.cache_resource
def get_database_connection():
    return Database()
```

---

## Environment Setup

### Required Environment Variables

Create a `.env` file in the project root:
```bash
# Google Gemini API
GOOGLE_API_KEY=your_gemini_api_key_here

# Optional: Database configuration
DB_NAME=bitcoin_analysis.db

# Optional: API rate limiting
API_RATE_LIMIT=60  # requests per minute
```

### Installation

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install streamlit pandas numpy scipy yfinance requests
pip install python-dotenv textblob plotly google-generativeai

# Run application
streamlit run app.py
```

### Required Python Packages
```
streamlit>=1.28.0
pandas>=2.0.0
numpy>=1.24.0
scipy>=1.10.0
yfinance>=0.2.28
requests>=2.31.0
python-dotenv>=1.0.0
textblob>=0.17.1
plotly>=5.17.0
google-generativeai>=0.3.0
```

---

## Key Dependencies

### Data Sources

#### yfinance
- **Purpose**: Historical Bitcoin price data
- **Ticker**: `BTC-USD`
- **Intervals**: 1m, 2m, 5m, 15m, 30m, 60m, 1h, 1d
- **Periods**: 24h, 7d, 30d

#### CoinGecko API
- **Endpoint**: `https://api.coingecko.com/api/v3`
- **Data**: Market cap, volume, supply
- **Rate Limit**: ~50 calls/min (free tier)
- **Retry Strategy**: 3 attempts with exponential backoff

#### CryptoCompare
- **Endpoint**: `https://min-api.cryptocompare.com/data/v2/news/`
- **Data**: Crypto news articles
- **Limit**: 5 items per request

### AI/ML Libraries

#### Google Gemini API
- **Model**: `gemini-2.0-flash-thinking-exp-1219`
- **Purpose**: Market analysis generation
- **Configuration**:
  - Temperature: 1.0
  - Top-p: 0.95
  - Max output tokens: 8192

#### TextBlob
- **Purpose**: News sentiment analysis
- **Returns**: Polarity (-1 to +1), Subjectivity (0 to 1)

#### scipy
- **Function**: `scipy.signal.find_peaks`
- **Purpose**: Support/resistance level detection

---

## API Integration

### Google Gemini Setup

```python
import google.generativeai as genai

# Configuration
genai.configure(api_key=os.getenv('GOOGLE_API_KEY'))

generation_config = {
    "temperature": 1,
    "top_p": 0.95,
    "top_k": 64,
    "max_output_tokens": 8192,
}

model = genai.GenerativeModel(
    model_name="gemini-2.0-flash-thinking-exp-1219",
    generation_config=generation_config
)

# Usage
chat = model.start_chat(history=[])
response = chat.send_message(prompt)
analysis = response.text
```

### Error Handling Pattern

```python
try:
    # Primary operation
    data = fetch_from_api()
except requests.exceptions.RequestException as e:
    logger.error(f"API request failed: {e}")
    # Fallback to cached data
    data = get_cached_data()
except Exception as e:
    logger.error(f"Unexpected error: {e}")
    # Return safe default
    data = get_default_data()
```

---

## Common Tasks

### Running the Application

```bash
# Development mode
streamlit run app.py

# Production mode (with custom port)
streamlit run app.py --server.port 8080 --server.address 0.0.0.0
```

### Database Management

```python
# Initialize database
db = Database('bitcoin_analysis.db')

# Save data
db.save_price_data(dataframe)
db.save_technical_indicators(dataframe)

# Retrieve data
recent_data = db.get_latest_price_data(limit=100)

# Cleanup old data (30 days)
db.cleanup_old_data(days=30)
```

### Adding New Tabs

1. **Define tab in `main()` function**:
```python
tab1, tab2, tab3, tab4, tab5, tab6 = st.tabs([
    "💰 Price Data",
    "📊 Technical Analysis",
    "📰 News Analysis",
    "🎯 Market Overview",
    "💹 Futures Calculator",
    "🆕 New Tab"  # Add here
])
```

2. **Implement tab content**:
```python
with tab6:
    st.subheader("New Feature")
    # Add your content here
```

### Custom Indicator Integration

```python
# In technical_indicators.py
@staticmethod
def calculate_custom_indicator(df: pd.DataFrame) -> pd.DataFrame:
    """Calculate your custom indicator"""
    df['CUSTOM'] = df['Close'].rolling(window=20).apply(
        lambda x: custom_calculation(x)
    )
    return df

# In app.py - add to chart
fig.add_trace(
    go.Scatter(
        x=data.index,
        y=data['CUSTOM'],
        name='Custom Indicator',
        line=dict(color='cyan')
    )
)
```

---

## Troubleshooting

### Common Issues

#### 1. Gemini API Errors

**Symptom**: "GOOGLE_API_KEY not found" or empty analysis

**Solution**:
```bash
# Verify .env file exists
ls -la .env

# Check key is set
grep GOOGLE_API_KEY .env

# Test in Python
import os
from dotenv import load_dotenv
load_dotenv()
print(bool(os.getenv('GOOGLE_API_KEY')))
```

#### 2. Rate Limiting (CoinGecko)

**Symptom**: 429 status code errors

**Solution**: Already implemented in `bitcoin_information_collector.py`
- Automatic retry with exponential backoff
- Caching with 60s TTL
- Consider upgrading to paid tier for higher limits

#### 3. Database Lock Issues

**Symptom**: "database is locked" error

**Solution**:
```python
# Ensure proper connection handling
try:
    conn = sqlite3.connect(self.db_name)
    # Operations
finally:
    if conn:
        conn.close()
```

#### 4. Streamlit Widget Key Conflicts

**Symptom**: "DuplicateWidgetID" error

**Solution**:
```python
# Add unique keys to all widgets
st.button("Refresh", key="unique_refresh_btn")
st.selectbox("Options", [...], key="unique_select")
```

#### 5. Missing Technical Indicators

**Symptom**: NaN values in indicator columns

**Solution**:
```python
# Ensure sufficient data points
data = data_collector.get_bitcoin_data(period="30d", interval="1h")
# Most indicators need 50+ periods

# Drop NaN rows
data = data.dropna()
```

### Debugging Tips

1. **Enable debug logging**:
```python
import logging
logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger(__name__)
logger.debug("Debug message")
```

2. **Streamlit debug mode**:
```python
st.write("Debug:", variable_name)
st.json(data_dict)
st.dataframe(df)
```

3. **Test API responses**:
```python
# In market_predictor.py
print(f"API Key present: {bool(self.gemini_api_key)}")
print(f"Response type: {type(response)}")
print(f"Response: {response.text[:200]}")
```

---

## Performance Optimization

### Caching Strategy

```python
# Cache expensive computations
@st.cache_data(ttl=300)  # 5 minutes
def calculate_indicators(data):
    return TechnicalIndicators.calculate_all(data)

# Cache API calls
@st.cache_data(ttl=60)  # 1 minute
def fetch_market_data():
    return data_collector.get_bitcoin_data()

# Cache resources (objects)
@st.cache_resource
def get_database():
    return Database()
```

### Database Optimization

```python
# Regular cleanup
db.cleanup_old_data(days=30)

# Index critical columns
cursor.execute('''
    CREATE INDEX IF NOT EXISTS idx_timestamp
    ON price_data(timestamp)
''')

# Batch inserts
cursor.executemany('''
    INSERT INTO price_data VALUES (?, ?, ?, ?, ?, ?)
''', data_rows)
```

---

## Security Considerations

### Environment Variables
- **Never commit** `.env` file to version control
- Add to `.gitignore`:
```
.env
.env.local
*.db
__pycache__/
*.pyc
```

### API Key Protection
```python
# Load from environment only
api_key = os.getenv('GOOGLE_API_KEY')

# Never log or display keys
logger.info(f"API Key present: {bool(api_key)}")  # Good
logger.info(f"API Key: {api_key}")  # BAD!
```

### Input Validation
```python
# Validate user inputs in futures calculator
if entry_price <= 0 or exit_price <= 0:
    st.error("Prices must be greater than 0")
    return

if position_type == "Long" and stop_loss >= entry_price:
    st.error("Stop loss must be below entry for longs")
    return
```

---

## Testing Guidelines

### Unit Testing Template

```python
import pytest
from technical_indicators import TechnicalIndicators
import pandas as pd

def test_rsi_calculation():
    # Arrange
    data = pd.DataFrame({
        'Close': [100, 102, 101, 103, 105, 104, 106, 108]
    })

    # Act
    result = TechnicalIndicators.calculate_rsi(data)

    # Assert
    assert 'RSI' in result.columns
    assert 0 <= result['RSI'].iloc[-1] <= 100
```

### Integration Testing

```python
def test_full_analysis_pipeline():
    # Fetch data
    data = data_collector.get_bitcoin_data()
    assert data is not None

    # Calculate indicators
    data_with_indicators = TechnicalIndicators.calculate_all(data)
    assert 'RSI' in data_with_indicators.columns

    # Run prediction
    news = data_collector.get_crypto_news()
    results = predictor.predict_next_price_range(data_with_indicators, news)
    assert 'technical_score' in results
```

---

## Future Development Ideas

### Potential Enhancements

1. **Multi-Cryptocurrency Support**
   - Add ETH, SOL, BNB tracking
   - Comparative analysis features

2. **Alert System**
   - Price alerts via email/SMS
   - Technical signal notifications
   - Custom condition triggers

3. **Backtesting Framework**
   - Test strategies on historical data
   - Performance metrics (Sharpe, Max DD)
   - Strategy optimization

4. **Portfolio Tracking**
   - Multi-position management
   - P&L tracking
   - Risk metrics per portfolio

5. **Advanced ML Models**
   - LSTM for price prediction
   - Ensemble methods
   - Feature importance analysis

6. **Social Media Integration**
   - Twitter sentiment analysis
   - Reddit discussion tracking
   - Influencer activity monitoring

---

## AI Assistant Guidelines

### When Working on This Codebase

1. **Always read files before modifying**: Use `Read` tool to understand current implementation

2. **Maintain consistent styling**: Follow existing patterns in `app.py` for UI elements

3. **Test API integrations**: Verify Gemini API calls work before committing changes

4. **Update database schema carefully**: Consider migration strategy for existing data

5. **Preserve caching mechanisms**: Don't remove `@st.cache_data` decorators without good reason

6. **Document new features**: Add docstrings and update this CLAUDE.md file

7. **Error handling first**: Always implement try-except blocks for external API calls

8. **Consider performance**: Use caching for expensive computations

### Common Modification Patterns

#### Adding New Analysis Section
1. Create function in appropriate module
2. Add to `predict_next_price_range()` results
3. Display in UI with proper formatting
4. Save to database if needed

#### Modifying AI Prompts
1. Edit `get_market_analysis()` in `market_predictor.py`
2. Test with various market conditions
3. Adjust parsing in `parse_llm_analysis()`

#### Adding Data Sources
1. Create collector class with retry logic
2. Add caching decorator
3. Integrate into main data flow
4. Update database schema if persisting

---

## Contact and Support

### Repository Structure
- **Main Branch**: Production-ready code
- **Development**: Feature development
- **Issue Tracker**: Bug reports and feature requests

### Key Files for Common Tasks
- **UI Changes**: `app.py`
- **Indicator Logic**: `technical_indicators.py`
- **AI Analysis**: `market_predictor.py`
- **Data Sources**: `data_collector.py`, `bitcoin_information_collector.py`
- **Database**: `database.py`
- **Risk Calculator**: `futures_calculator.py`

---

## Version History

### v1.0.0 (Current)
- Streamlit dashboard with 5 tabs
- Technical analysis with 8+ indicators
- AI-powered market insights via Gemini 2.0
- News sentiment analysis
- Futures calculator
- SQLite persistence

### Planned Releases
- v1.1.0: Multi-crypto support
- v1.2.0: Alert system
- v2.0.0: Backtesting framework

---

## Appendix: Quick Reference

### Important File Locations
- Main app: `app.py:1304` (main function)
- Gemini integration: `market_predictor.py:304`
- Technical indicators: `technical_indicators.py:12`
- Database schema: `database.py:41`

### Key Configuration Values
- Cache TTL: 60 seconds
- Support/Resistance window: 20 periods
- RSI period: 14
- MACD: 12/26/9
- Bollinger Bands: 20 periods, 2σ

### API Endpoints
- CoinGecko: `https://api.coingecko.com/api/v3`
- CryptoCompare: `https://min-api.cryptocompare.com/data/v2/news/`
- yfinance: Internal API (BTC-USD ticker)

### Scoring Formulas
```python
# Technical Score (0-1)
technical_score = (rsi_score * 0.4) + (ma_trend * 0.3) +
                  (price_above_ma * 0.2) + (volume_trend * 0.1)

# Sentiment Score (0-1)
sentiment_score = min(max((avg_sentiment + 1) / 2, 0), 1)

# Combined Market Score
combined_score = (technical_score * 0.6) + (sentiment_score * 0.4)
```

---

**Last Updated**: 2025-11-23
**Document Version**: 1.0
**Maintained By**: Development Team
