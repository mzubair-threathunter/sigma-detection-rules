# sigma-detection-rules

Sigma detection rules for common threats, mapped to MITRE ATT&CK.

## Rules
- `win_powershell_encoded_command.yml`: detects PowerShell launched with an encoded command (T1059.001).

## Testing
Tested against synthetic Sysmon Event ID 1 records in a lab. Convert to your SIEM with `sigmac` or `sigma-cli`.

## Data note
Rules and test data are original and contain no real environment details.
