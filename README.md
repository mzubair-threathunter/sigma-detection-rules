## How it works

The rule matches Windows process creation events (Sysmon Event ID 1, or Security Event ID 4688 with command-line logging) where:

1. The process image ends with `powershell.exe` or `pwsh.exe`.
2. The command line contains an encoded-command flag such as `-enc`, `-EncodedCommand`, or `-ec`.

Both conditions must match, which keeps false positives low.

## Example event that matches

```
Image:       C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
CommandLine: powershell.exe -NoProfile -enc SQBFAFgAIAAoAE4AZQB3AC0ATwBiAGoAZQBjAHQAIAA...
```

## Known false positives
Administrative scripts that deliberately use encoded commands. Review these and add an allowlist entry for approved tooling.

## Next steps
- Add a second rule for suspicious PowerShell download cradles (T1105)
- Add conversion examples for Splunk and Microsoft Sentinel
