# Localization review · 1.10 r1

The baseline was the installed Spanish translation supplied by kaoskinkae. The comparison used the 1.10 English resources in the same application. No private files, diagnostic logs or account details are distributed.

## Findings and changes

- Rebuilt the malformed runtime table using the 193 keys expected by version 1.10. Replaced obsolete numeric keys and removed repeated assignments.
- Restored the missing Boolean class label, corrected untranslated commands and distinguished a new sibling from a new child in menus and the Touch Bar.
- Preserved format specifiers, line breaks, technical literals and interface markers. Excluded tables without a corresponding non-empty English table in this build.

## Validation

| Check | Result |
| --- | --- |
| English reference | 18 non-empty tables and 5 empty tables |
| Spanish keys | 682 of 682 across the 18 non-empty tables |
| Runtime and interface | 193 runtime keys and 489 other keys |
| macOS plutil syntax and key comparison | Passed for all 18 tables |
| Placeholder sequence and line break count | Matched for all 682 entries |
| ZIP integrity | Passed |
| Personal test | kaoskinkae reported successful use on macOS Tahoe 26.7.3 |

The checks cover the supplied tables. They do not prove that every dialog has been exercised, that every label fits, or that text embedded directly in the executable is translated. Other operating systems and app versions are unverified.

SHA-256 of `PlistEdit-Pro-1.10-es-r1.zip`

```text
e3f7745b68c74d24f8fd321702e7af4655bdde11a8fde60bbc116094e0755bf4
```
