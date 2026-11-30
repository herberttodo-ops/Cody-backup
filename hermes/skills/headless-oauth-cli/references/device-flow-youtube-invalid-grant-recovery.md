# YouTube Device Flow Recovery: invalid_grant Error

## Error Signature

```
google.auth.exceptions.RefreshError: ('invalid_grant: Bad Request', {'error': 'invalid_grant', 'error_description': 'Bad Request'})
```

This occurs when YouTube OAuth credentials in `~/.config/youtube_credentials.json` have expired or been revoked.

## Symptoms in Pipeline Context

- Videos are produced successfully (TTS, images, render, Google Drive upload all complete)
- Pipeline fails at final publishing step
- arm_log.json shows `"status": "failed"` for multiple consecutive slots
- Recent pipeline logs show the above error when attempting direct YouTube upload

## Recovery Workflow

1. **Run the device flow script:**
   ```bash
   python3 ~/.hermes/scripts/youtube_oauth_device.py
   ```

2. **User authorization:**
   - Script outputs: `https://www.google.com/device` + a device code (e.g., `LBQ-NVX-ZCHH`)
   - User visits the URL on any browser (phone, laptop, etc.)
   - User enters the code
   - User signs in with the YouTube channel account
   - User grants `YouTube Data API v3` permission

3. **Wait for completion:**
   - Script polls Google for authorization
   - On success, saves fresh credentials to `~/.config/youtube_credentials.json`
   - Returns: `✅ SUCCESS! Credentials saved...`

4. **Verify:**
   ```python
   from google.oauth2.credentials import Credentials
   from pathlib import Path
   import json

   creds_data = json.load(open(Path.home() / '.config/youtube_credentials.json'))
   credentials = Credentials.from_authorized_user_info(creds_data, ['https://www.googleapis.com/auth/youtube'])
   print(f"Valid: {credentials.valid}, Expired: {credentials.expired}")
   ```

## Automation Note

When running in background for remote user authorization:

```python
# Start in background
subprocess.Popen(['python3', '~/.hermes/scripts/youtube_oauth_device.py'])

# Poll process output to capture the device code for user
# User completes auth, script auto-saves credentials
```

## Prevention

Credentials typically last 6+ months. Re-auth required when:
- Google account security change
- OAuth app permissions revoked
- Refresh token expiry (rare with refreshed use)

Monitor for: consecutive `"status": "failed"` in pipeline logs with `invalid_grant` error pattern.

## Reference Session

- Date: 2026-11-29
- Context: Tales Untold pipeline, 9 videos backlog published after OAuth restore
- Videos produced but not published: Nov 26-29 (4 days)
