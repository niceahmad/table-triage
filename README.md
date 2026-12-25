# Table Triage

Table Triage is a single-file, offline CSV quality checker. It helps inspect a local dataset before using it in a spreadsheet or another workflow.

## Getting started
Download `index.html` and open it in a modern browser. Choose a UTF-8 CSV file and select Analyze CSV. Use Load sample CSV to explore without a file. The header checkbox controls whether the first record is treated as column names.

## What it checks
The overview reports row and column counts, missing cells, duplicate or empty headers, inconsistent row widths, and potential spreadsheet formula risks. Issue tables show locations for review. Quoted commas, escaped double quotes, and quoted newlines are supported.

## Privacy and limits
Processing happens in the browser with no network requests or automatic storage. The original file is not modified. Clearing data removes app-held references, but is not forensic erasure.

Only comma-separated UTF-8 files up to 10 MiB are supported. Malformed quoting causes an error. Large files may slow the browser; displayed details are limited. Formula-risk detection is a warning, not a guarantee of spreadsheet safety.

## Testing
Open `index.html` and select Run self-tests. In a local Edge test, the sample analyzed 9 records and all 52 built-in synthetic tests passed.

## Contributing
Issues and pull requests are welcome. Use small synthetic CSV examples when reporting problems, rather than sensitive datasets.

## License
MIT. See [LICENSE](LICENSE).
