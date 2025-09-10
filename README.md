# What-If Analysis Frontend

Interactive web interface for the What-If Analysis system with real-time constraint adjustments and scenario comparison.

## Features

- **Interactive Dashboard**: Adjust resource rates, hours, and task parameters in real-time
- **Impact Preview**: See immediate cost and duration estimates as you modify constraints
- **Scenario Comparison**: Compare original vs custom scenarios side-by-side
- **CMS Integration**: Connect to CMS processes for live data optimization
- **Independent Scenarios**: Impact Preview operates independently from What-If Analysis results

## Setup

1. Update API URL in `script.js`:
```javascript
this.apiBaseUrl = 'http://localhost:8002'; // For local development
// or
this.apiBaseUrl = 'https://your-backend.up.railway.app'; // For production
```

2. Serve the frontend:
```bash
# Using Python
python -m http.server 3000

# Using Node.js
npx serve . -p 3000

# Or open index.html directly in browser
```

## Usage

1. **Select Process**: Choose from dropdown or connect to CMS
2. **Optimize**: Click "Optimize Process" to get baseline scenarios
3. **Adjust Constraints**: Use sliders to modify resource rates and task parameters
4. **Preview Impact**: See real-time estimates in Impact Preview section
5. **Update Scenario**: Create custom scenario for comparison
6. **Compare**: View differences between original and custom scenarios
7. **Reset**: Return to original values

## Files

- `index.html` - Main dashboard interface
- `script.js` - JavaScript application logic
- `styles.css` - UI styling
- `script_backup.js` - Backup of previous version

## Deployment

For static hosting (Netlify, Vercel, GitHub Pages):
1. Update API URL to your deployed backend
2. Deploy the frontend folder
3. Ensure CORS is configured on backend for your domain
