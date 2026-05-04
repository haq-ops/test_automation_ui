Test Automation UI Project
Requirements
Python 3.x
pip
Setup Instructions
Install dependencies:
```
   pip install playwright openpyxl
   ```
Install browsers:
```
   python -m playwright install
   ```
Run the Test
```
python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png" --slow-mo-ms 2000
```
Output
Execution results are saved to `execution_results.csv`
