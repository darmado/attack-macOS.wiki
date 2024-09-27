## Summary

All scripts are based on MITRE ATT&CK, CTI, public research, and adversary emulation work. 100% of the scripts include interoperable default functions within the script, wrapper scripts, automation tools, or external orchestration frameworks. This approach ensures that the telemetry scripts can be extended, scaled, and integrated into broader security operations without compromising their core functionality.

##

### Key Design Principles

The design principle behind the Required Functions is to ensure that the script is modular and consistent and that each function can interoperate seamlessly. These functions form the core components that handle logging, encoding, encryption, and output management, ensuring that all telemetry scripts work together cohesively.


1. **Modularity**  
   Each function is self-contained, encapsulating a single task or behavior (e.g., logging, timestamping, encryption). This allows each function to be reused across different scripts without modification and enables easy debugging and updates.

2. **Interoperability**  
   The functions are designed to work together in a chain. For example, the output from telemetry commands can be **logged**, **encoded**, and **encrypted**, before being **exfiltrated** if required. Each function passes its output to the next, ensuring smooth operation. For instance, if `--encode` is passed, the `encode_output()` function is invoked after the data is gathered, then the output can be passed to `encrypt_data()` if encryption is required, and then logged or exfiltrated using `exfiltrate_http()` or `exfiltrate_dns()`.

3. **Separation of Concerns**  
   By separating each task (logging, encryption, encoding) into its function, the code remains clean and easy to maintain. Each function is focused on a specific task, making the overall data processing flow clear and reducing the risk of errors.

4. **Consistent Structure**  
   The same set of required functions ensures uniformity across different scripts. This makes it easier for security teams to understand and extend the scripts, as the functions follow the same structure and handle encoding, encryption, logging, and exfiltration predictably.

5. **Scalability and Flexibility**  
   Since all output is managed through global variables, adding additional features (like a new exfiltration method or a different encryption algorithm) can be done without breaking existing functionality. Using the `main()` function ensures that arguments are parsed and passed to the appropriate tasks as needed.

##

### Interoperability

These scripts' functions are designed to be interoperable, not just with each other but also with external wrapper scripts or automation frameworks' ability to control and integrate them. This interoperability ensures that the telemetry scripts can be orchestrated and extended by higher-level automation without breaking the core logic.

1. **Modular Control**  
   Since each function encapsulates a specific task (e.g., gathering data, logging, encoding), wrapper scripts can invoke particular functions based on the desired telemetry needs; for example, a wrapper script can execute the `get_user()` function from multiple telemetry scripts to collect user context across various techniques or directly call `log_and_append()` to handle uniform logging.

2. **Standardized Inputs and Outputs**  
   All functions follow a standardized approach for input (via arguments) and output (via global variables and logging). This ensures that wrapper scripts can interact with these functions uniformly. For example, if multiple scripts are handling different TTPs, the outputs can be encoded consistently using `encode_output()`, making it easier for a higher-level script to process and manipulate the data.

3. **Function Chaining via Arguments**  
   Wrapper scripts can leverage arguments to control the flow of the telemetry script dynamically. By passing arguments like `--encode`, `--log`, or `--exfil`, the wrapper script can activate specific functionalities without needing to modify the internal logic of each script. This allows for seamless chaining of telemetry gathering, encoding, and exfiltration steps, controlled externally by the wrapper.

4. **Centralized Logging and Exfiltration**  
   By using the provided `log()` and exfiltration functions (`exfiltrate_http()`, `exfiltrate_dns()`), wrapper scripts can centralize how data is logged or exfiltrated across multiple scripts. For instance, a higher-level script can coordinate telemetry gathering across different ATT&CK techniques and exfiltrate the combined logs through a single exfiltration function, ensuring consistency in handling data.

5. **Scalability Across Multiple Techniques**  
   The functions are built to handle specific TTPs, but wrapper scripts can quickly scale the execution to cover multiple techniques in a single run. The modular design allows other scripts to control the execution flow by collecting logs from various sources or encrypting output before exfiltration without requiring changes to the underlying scripts.

##



## Core Functions & Design

1. **Use Native macOS Tools**  
   Every script must rely solely on native macOS utilities. Don't use third-party tools or dependencies.

2. **Produce Relevant Telemetry**  
   The commands should only produce the telemetry necessary to monitor or analyze the technique or sub-technique implemented.

3. **Wrap Commands in Functions**  
   Each telemetry command must be encapsulated in a function that a user-passed argument can invoke.

4. **Focused on the Relevant TTP**  
   Ensure the script is designed around a specific TTP (e.g., an ATT&CK technique). For sub-techniques, include relevant variants in the script to cover multiple aspects of the TTP.
##


### Global Variables and Function Templates

Every script includes the following **global variables** and **function templates** as a base structure.

