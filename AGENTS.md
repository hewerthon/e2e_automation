# AGENTS.md

## Project Overview
This is a **Python-based E2E automation testing framework** for web applications using Selenium WebDriver. The project supports both **Pytest** and **Behave (BDD)** testing approaches.

**Target Application**: http://thetestingworld.com/testings/  
**Primary Use Case**: User registration workflow testing

---

## Project Structure

```
e2e_automation/
├── Base/                      # WebDriver initialization
│   └── InitiateDriver.py      # Browser setup (Chrome/Firefox)
├── ConfigurationFiles/        # Configuration files
│   ├── Config.cfg             # App URL, browser settings
│   └── Elements.cfg           # Element locators
├── DataGenerate/              # Test data generation
│   └── DataGen.py             # Excel data reader
├── Driver/                    # WebDriver executables
│   ├── chromedriver.exe
│   └── geckodriver.exe
├── Features/                  # BDD test definitions
│   ├── environment.py         # Behave hooks
│   └── Registration.feature   # Gherkin scenarios
│   └── Steps/
│       └── StepDefination.py  # Step implementations
├── Library/                   # Utility modules
│   └── ConfigReader.py        # Config/element reader
├── Pages/                     # Page Object Model
│   └── RegistrationPage.py   # Registration page actions
├── TestCases/                 # Pytest test cases
│   ├── test_TC_001_Registration_ValidData.py
│   └── test_TC_002_Registration_InvalidDate.py
├── ParseJson.py               # JSON parsing utility
└── RequestAPI.py              # API request utility
```

---

## Key Technologies

- **Python 3.x**
- **Selenium WebDriver** - Browser automation
- **Pytest** - Unit/integration testing framework with parametrization
- **Behave** - BDD framework (Gherkin syntax)
- **openpyxl** - Excel data source integration
- **configparser** - INI-style configuration management

---

## Testing Approaches

### 1. Pytest (Test Cases)
- Located in `TestCases/` directory
- Uses `@pytest.mark.parametrize` for data-driven testing
- Test data from Excel via `DataGen.data_generator()`
- Example: `test_TC_001_Registration_ValidData.py`

### 2. Behave/BDD (Features)
- Located in `Features/` directory
- Gherkin syntax in `.feature` files
- Step definitions in `Features/Steps/StepDefination.py`
- Hooks in `Features/environment.py`

---

## Running Tests

### Pytest Tests
```bash
# Run all pytest tests
pytest TestCases/

# Run specific test file
pytest TestCases/test_TC_001_Registration_ValidData.py

# Run with verbose output
pytest -v TestCases/
```

### Behave Tests
```bash
# Run all BDD scenarios
behave Features/

# Run specific feature
behave Features/Registration.feature
```

---

## Configuration

### Browser Configuration
Edit `ConfigurationFiles/Config.cfg`:
```ini
[Details]
Application_URL = http://thetestingworld.com/testings/
Browser = Chrome  # Options: Chrome, Firefox
```

### Element Locators
Edit `ConfigurationFiles/Elements.cfg`:
```ini
[Registration]
username_name = <locator_value>
password_name = <locator_value>
email_name = <locator_value>
```

---

## Important Notes for AI Agents

### Driver Path Issues
⚠️ **Current Limitation**: Hard-coded Windows paths exist in multiple files:
- `Base/InitiateDriver.py`: Lines 10, 13, 16
- `Features/environment.py`: Line 5
- `DataGenerate/DataGen.py`: Line 5

**Action Required**: When modifying these files, use relative paths or configuration-based paths:
```python
# Bad (current)
path = 'C:\\Users\\hsouza\\Projects\\Drivers\\chromedriver.exe'

# Good (recommended)
import os
path = os.path.join(os.path.dirname(__file__), '..', 'Driver', 'chromedriver.exe')
```

### Selenium Deprecation
⚠️ **Deprecated Methods**: Code uses `find_element_by_name()` which is deprecated in Selenium 4+.

**Modern Approach**:
```python
# Old (current code)
driver.find_element_by_name('username')

# New (Selenium 4+)
from selenium.webdriver.common.by import By
driver.find_element(By.NAME, 'username')
```

### Page Object Model
- POM classes in `Pages/` directory
- Constructor accepts WebDriver instance: `__init__(self, obj)`
- Methods should accept parameters (current implementation ignores passed params)

### Data-Driven Testing
- Excel file expected at: `C:\\Users\\hsouza\\Projects\\E2EAutomation\\Data.xlsx`
- Format: Column 1 = username, Column 2 = password
- Sheet name: `Folha1`

---

## Code Style Guidelines

1. **Imports**: Standard library → Third-party → Local modules
2. **Naming**: 
   - Functions: `snake_case`
   - Classes: `PascalCase`
   - Constants: `UPPER_SNAKE_CASE`
3. **Docstrings**: Minimal (see `ConfigReader.py` for example format)
4. **Line Length**: No strict limit observed
5. **Global Variables**: Used in driver initialization (consider refactoring)

---

## Common Workflows

### Adding a New Test Case (Pytest)
1. Create `test_TC_XXX_<description>.py` in `TestCases/`
2. Import required modules: `Base.InitiateDriver`, `Pages.*`
3. Use `@pytest.mark.parametrize` for data-driven tests
4. Follow pattern: `InitiateDriver.start_browser()` → actions → `driver.close()`

### Adding a New BDD Scenario
1. Add scenario to `Features/Registration.feature` (or create new `.feature`)
2. Implement step definitions in `Features/Steps/StepDefination.py`
3. Use `context.driver` to access WebDriver instance

### Adding New Page Objects
1. Create class in `Pages/` directory
2. Accept driver in `__init__(self, obj)`
3. Use `ConfigReader.fetch_element_locators()` for locators
4. Create action methods (e.g., `enter_username()`, `click_submit()`)

---

## Dependencies

**Likely Requirements** (create `requirements.txt` if missing):
```
selenium>=3.141.0
pytest>=6.0.0
behave>=1.2.6
openpyxl>=3.0.0
```

**Install**:
```bash
pip install -r requirements.txt
```

---

## Known Issues & Technical Debt

1. **Hard-coded paths** - Need to use relative/config-based paths
2. **Deprecated Selenium methods** - Upgrade to Selenium 4 locator strategy
3. **Page Object params ignored** - `RegistrationPage` methods don't use passed parameters
4. **Global driver variable** - Violates encapsulation, consider context manager
5. **Missing requirements.txt** - Dependencies not tracked
6. **Empty README.md** - No project documentation
7. **Test data path** - Excel file path is environment-specific

---

## Architecture Decisions

### Why Two Testing Frameworks?
Project supports both **Pytest** (technical tests) and **Behave** (BDD for stakeholders). Choose based on audience:
- **Pytest**: Developer-focused, data-driven testing
- **Behave**: Business-readable scenarios in Gherkin

### Configuration Strategy
Uses INI files (`Config.cfg`, `Elements.cfg`) with `configparser`:
- **Pros**: Simple, human-readable, no dependencies
- **Cons**: Limited data types, no nesting

### Driver Management
Uses local `Driver/` directory with executables:
- **Alternative**: Consider `webdriver-manager` for automatic driver management

---

## Quick Start for AI Agents

**To modify tests**:
1. Check `ConfigurationFiles/Config.cfg` for target URL
2. Review `Pages/RegistrationPage.py` for available actions
3. Add test in `TestCases/` (Pytest) or `Features/` (Behave)

**To fix path issues**:
1. Search for hard-coded paths: `grep -r "C:\\\\" .`
2. Replace with `os.path.join()` relative paths
3. Update `Driver/` references to use project root

**To add new page**:
1. Create `Pages/<PageName>Page.py`
2. Follow `RegistrationPage.py` pattern
3. Add element locators to `ConfigurationFiles/Elements.cfg`

---

## Contact & Contributions

**Author**: hewerthon-de-souza (hewerthon@outlook.com)

When committing changes, include co-author:
```
Co-authored-by: hewerthon-de-souza <hewerthon@outlook.com>
```
