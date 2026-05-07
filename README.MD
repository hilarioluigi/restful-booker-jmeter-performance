# Automation Exercise JMeter
A performance test project for Restful Booker using JMeter.

# 🛠 Tools
- **Performance Testing Tool:** JMeter
- **CI/CD:** Github

# Overview

# 📥 Installation & Setup
### Prerequisites
1. **Java:**
    - Download the [latest version](https://www.oracle.com/java/technologies/downloads/) (Check version with ```java -version```). 
    - Set the ```JAVA_HOME``` environment variables
    - Add ```%JAVA_HOME%\bin``` **(Windows)** or ```$JAVA_HOME/bin``` **(macOS/Linux)** to your system ```PATH```
2. **JMeter:**
    - Download the Apache JMeter [Binaries](https://jmeter.apache.org/download_jmeter.cgi) and extract to desired location.
    - Set the ```JMETER_HOME``` environment variables
    - Add ```%JMETER_HOME%\bin``` **(Windows)** or ```$JMETER_HOME/bin``` **(macOS/Linux)** to your system ```PATH```

    *Note: Check this [Path Guide](https://www.java.com/en/download/help/path.html) for windows, macOS, and Linux.*

### Project Setup
1. Clone the repository
```bash
git clone https://github.com/hilarioluigi/restful-booker-jmeter-performance.git
```
2. Navigate to the project folder
```bash
cd restful-booker-jmeter-performance
```

3. Create the results directories
```bash
mkdir -p results/raw results/reports
```

# 🚀 Execution
## Option 1: CLI (Recommended)
Use CLI mode for resource efficiency and more accurate results
```bash
jmeter -n -t script/restful-booker.jmx \
-l results/raw/test_$(date +%Y%m%d_%H%M%S).jtl \
-e -o results/reports/test_$(date +%Y%m%d_%H%M%S) \
-Jusername=<YOUR_USERNAME> \
-Jpassword=<YOUR_PASSWORD>
```
*Note: You can find the default credential in the [API Documentation](https://restful-booker.herokuapp.com/apidoc/index.html#api-Auth-CreateToken).*

## Option 2: JMeter GUI
Only use the GUI mode for script development and debugging.

```bash
jmeter -t script/restful-booker.jmx
```

# 🤖 CI/CD Integration
This project uses **GitHub Actions** to automatically execute the test suite on every push to the ```main``` branch. Credentials are securely managed via ***GitHub Secrets***.