# RITAgent

A Java agent for IBM Rational Integration Tester that dynamically extends the timeout for stub execution, particularly useful when working with web services on remote servers experiencing delays due to low bandwidth connections.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [How It Works](#how-it-works)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
  - [Method 1: Automatic Configuration](#method-1-automatic-configuration)
  - [Method 2: Manual Configuration](#method-2-manual-configuration)
- [Configuration Parameters](#configuration-parameters)
- [Project Structure](#project-structure)
- [Building from Source](#building-from-source)
- [Logging](#logging)
- [Troubleshooting](#troubleshooting)
- [Technical Details](#technical-details)

## Overview

RITAgent is a Java instrumentation agent that modifies the runtime behavior of IBM Rational Integration Tester (RIT) to increase stub execution timeouts. This is particularly useful when testing web services that:
- Run on remote servers
- Experience network latency
- Have low bandwidth connections
- Require longer processing times

## Features

- **Dynamic Timeout Configuration**: Customize stub execution timeout values at runtime
- **Bytecode Instrumentation**: Uses Javassist to modify class behavior without source code changes
- **GUI Configuration Tool**: Easy-to-use dialog for setting timeout values
- **Comprehensive Logging**: Detailed logs for debugging and monitoring
- **Zero Code Changes**: Works as a Java agent without modifying RIT installation

## How It Works

RITAgent uses Java instrumentation to intercept and modify the `ScheduleExecutionTerminator` class in Rational Integration Tester at runtime. The agent:

1. **Loads as Java Agent**: Attaches to the JVM before the main application starts
2. **Intercepts Class Loading**: Monitors when RIT classes are loaded
3. **Modifies Bytecode**: When `ScheduleExecutionTerminator` is loaded, it:
   - Locates timeout-related fields (`delay` or `delayInMins`)
   - Injects code to set the timeout to the configured value
4. **Returns Modified Class**: The JVM loads the modified class with the new timeout

### Class Transformation Process

```
JVM Start → Java Agent premain() → ClassFileTransformer registered
           ↓
RIT Classes Loading → Agent intercepts ScheduleExecutionTerminator
           ↓
Javassist modifies constructor → Sets delay/delayInMins fields
           ↓
Modified bytecode loaded → RIT runs with extended timeout
```

## Prerequisites

- IBM Rational Integration Tester installed
- Java Runtime Environment (JRE) compatible with your RIT version
- RITAgent.jar file
- lib/javassist.jar (included in the project)

## Installation

1. **Download or Build RITAgent.jar**
   - Download the pre-built JAR from releases, or
   - Build from source (see [Building from Source](#building-from-source))

2. **Place the JAR File**
   - Copy `RITAgent.jar` to your RIT installation directory
   - Ensure `lib/javassist.jar` is in the `lib` subdirectory

3. **Configure RIT to Use the Agent**
   - Use the automatic configuration tool (recommended), or
   - Manually edit `IntegrationTester.ini`

## Usage

### Method 1: Automatic Configuration

Run the RITAgent JAR directly to launch the configuration dialog:

```bash
java -jar RITAgent.jar
```

The dialog will present three options:
- **YES**: Configure a custom timeout value (you'll be prompted to enter the value)
- **NO**: Use default timeout value (10 minutes)
- **CANCEL**: Exit without making changes

The tool automatically updates your `IntegrationTester.ini` file.

### Method 2: Manual Configuration

Edit the `IntegrationTester.ini` file in your RIT installation directory:

1. Locate the `-vmargs` line
2. Add the following line immediately after `-vmargs`:

```
-javaagent:./RITAgent.jar=<timeout_value>
```

**Example:**

```ini
-vmargs
-javaagent:./RITAgent.jar=15
-Xmx8192m
```

This sets the timeout to 15 minutes.

### Full Example Configuration

```ini
-data
@user.home/.integrationtester/.eclipse/IntegrationTester/workspace
-product
com.ghc.ghTester.application.product
-application
com.ghc.ghTester.application.application
-name
IBM Rational Integration Tester
-vm
C:\Program Files\IBM\RationalIntegrationTester\jre\bin\j9vm\jvm.dll
-startup
plugins/org.eclipse.equinox.launcher_1.3.201.v20161025-1711.jar
--launcher.library
plugins/org.eclipse.equinox.launcher.win32.win32.x86_64_1.1.401.v20161122-1740
-install
C:/Program Files/IBM/RationalIntegrationTester
-vmargs
-javaagent:./RITAgent.jar=10
-Xmx8192m
```

## Configuration Parameters

### Java Agent Parameter

The agent accepts a single parameter: the timeout value in minutes.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| timeout | Integer | 10 | Timeout value in minutes for stub execution |

**Usage:**
```
-javaagent:./RITAgent.jar=<timeout_value>
```

**Examples:**
- `-javaagent:./RITAgent.jar=5` - Sets timeout to 5 minutes
- `-javaagent:./RITAgent.jar=20` - Sets timeout to 20 minutes
- `-javaagent:./RITAgent.jar=10` - Sets timeout to 10 minutes (default)

### Timeout Field Compatibility

The agent automatically detects and modifies the appropriate timeout field:
- **`delay`**: Used in some RIT versions (value in minutes)
- **`delayInMins`**: Used in other RIT versions (value in minutes)

If neither field is found, the agent logs a warning indicating potential version incompatibility.

## Project Structure

```
RITAgent/
├── src/
│   └── com/
│       └── agent/
│           └── rit/
│               ├── Extender.java          # Main entry point and configuration
│               ├── CClassLoader.java      # Bytecode transformer
│               └── LoggingHelper.java     # Logging utility
├── lib/
│   └── javassist.jar                      # Bytecode manipulation library
├── MANIFEST.MF                             # JAR manifest with agent configuration
├── IntegrationTester.ini                   # Example RIT configuration
└── README.md                               # This file
```

### Key Classes

#### Extender.java
- **Purpose**: Main class for the Java agent
- **Methods**:
  - `premain(String args, Instrumentation inst)`: Entry point when running as Java agent
  - `main(String[] args)`: Entry point for GUI configuration tool
  - `updateRITConfig(String timeout, boolean removeAgent)`: Updates IntegrationTester.ini

#### CClassLoader.java
- **Purpose**: Implements ClassFileTransformer to modify bytecode
- **Methods**:
  - `transform(...)`: Intercepts class loading and modifies ScheduleExecutionTerminator
  - `setTimeout(Integer timeout)`: Sets the timeout value

#### LoggingHelper.java
- **Purpose**: Singleton logger for debugging
- **Methods**:
  - `info(String msg)`: Log informational messages
  - `warning(String msg)`: Log warnings
  - `error(String msg)`: Log errors

## Building from Source

### Prerequisites
- Java Development Kit (JDK) 8 or higher
- Eclipse IDE (optional, project includes Eclipse configuration)

### Build Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/MaximDehtear/RITAgent.git
   cd RITAgent
   ```

2. **Compile the Source**
   ```bash
   javac -cp lib/javassist.jar -d bin src/com/agent/rit/*.java
   ```

3. **Create the JAR**
   ```bash
   jar cmf MANIFEST.MF RITAgent.jar -C bin . lib/
   ```

4. **Verify the Build**
   ```bash
   jar tf RITAgent.jar
   ```

### Using Eclipse

1. Import the project: File → Import → Existing Projects into Workspace
2. The project is pre-configured with `.project` and `.classpath` files
3. Build: Project → Build Project
4. Export JAR: File → Export → JAR file (use MANIFEST.MF)

## Logging

The agent creates detailed logs in the RIT installation directory:

**Log File**: `RITAgent_Log.txt`

**Log Content Includes**:
- Agent initialization
- Class transformation events
- Field detection and modification
- Timeout values applied
- Errors and warnings

**Example Log Output**:
```
INFO: Entered into ScheduleExecutionTerminator package
INFO: Got default ClassPool
INFO: Appended default class path
INFO: Got ScheduleExecutionTerminator class
INFO: Got constructor for ScheduleExecutionTerminator class
INFO: Found timeout field named as 'delay'. Patched with following value: 10
INFO: Leave ScheduleExecutionTerminator package
```

## Troubleshooting

### Common Issues

#### 1. Agent Not Loading
**Symptom**: No log file created, timeout not changed

**Solutions**:
- Verify `-javaagent` path is correct (use absolute path if needed)
- Ensure `lib/javassist.jar` exists relative to `RITAgent.jar`
- Check JVM arguments in IntegrationTester.ini are properly formatted

#### 2. Timeout Field Not Found
**Symptom**: Log shows "Cannot find timeout field"

**Cause**: RIT version uses different field names

**Solutions**:
- Check log file for exact message
- You may be using an incompatible RIT version
- Contact support or check RIT version compatibility

#### 3. Configuration Tool Doesn't Start
**Symptom**: GUI dialog doesn't appear

**Solutions**:
- Ensure GUI libraries are available (not headless JVM)
- Run with: `java -jar RITAgent.jar`
- Check Java version compatibility

#### 4. RIT Won't Start
**Symptom**: RIT fails to launch after agent configuration

**Solutions**:
- Remove the `-javaagent` line from IntegrationTester.ini
- Check for typos in the configuration
- Verify RITAgent.jar path is correct

### Debug Mode

Enable detailed logging by checking `RITAgent_Log.txt` after running RIT. The log shows:
- Whether the agent was loaded
- Which classes were transformed
- Which timeout fields were found and modified
- Any errors during transformation

## Technical Details

### Java Instrumentation API

RITAgent uses the Java Instrumentation API (`java.lang.instrument`) which allows:
- Modifying bytecode of classes before they are loaded
- Adding transformers that intercept class loading
- Redefining and retransforming classes at runtime

### Javassist Library

Javassist (Java Programming Assistant) is used for bytecode manipulation:
- Provides high-level API for modifying Java bytecode
- Allows code injection using Java syntax (not raw bytecode)
- Used to insert timeout configuration in class constructors

### Manifest Configuration

The `MANIFEST.MF` file configures the agent:

```
Premain-Class: com.agent.rit.Extender       # Entry point for -javaagent
Main-Class: com.agent.rit.Extender          # Entry point for java -jar
Boot-Class-Path: lib/javassist.jar          # Required libraries
Can-Redefine-Classes: true                  # Allow class redefinition
Can-Retransform-Classes: true               # Allow class retransformation
```

### Thread Safety

The LoggingHelper class uses double-checked locking singleton pattern to ensure thread-safe initialization in the multi-threaded RIT environment.

## License

Please refer to the repository for license information.

## Contributing

Contributions are welcome! Please submit issues and pull requests on GitHub.

## Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Check existing issues for solutions
- Review the log file for diagnostic information 
