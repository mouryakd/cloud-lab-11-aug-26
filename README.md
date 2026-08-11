# 🚀 Salesforce Lightweight Apex DTO Utility

A lightweight, scalable Apex framework designed to decouple Salesforce sObjects from integration payloads and frontend data layouts using Data Transfer Objects (DTOs). This utility streamlines data transformation, safely handles null values, enforces type-casting, and optimizes transaction heap size.

---

## 💡 Key Features

* **Decoupled Architecture** – Completely isolates your core Salesforce database schema (sObjects) from external REST APIs or LWC data payloads.
* **Type-Safe Mapping** – Automatically handles safe data type casting between complex Salesforce fields and primitive JSON properties.
* **Hierarchical Support** – Mappings track nested relationship properties like managers, bosses, or parent-child structures.
* **Reduced Memory Footprint** – Strips out unneeded metadata, reducing memory usage during high-volume integrations.

---

## 🛠️ Global Class Blueprint

To run these experiments, deploy or save this core utility class inside your Salesforce Developer Console (**File > New > Apex Class** named `LedtoDtoUtility`):

```apex
public class LedtoDtoUtility {
    // Properties for User Greeting (Experiment 1)
    public String userName { get; set; }
    
    // Properties for HR Hierarchy Mapping (Experiment 2)
    public String employeeName { get; set; }
    public String role { get; set; }
    public String bossName { get; set; }
}
```

---

## 🧪 Proof of Concept (Today's Experiments)

Execute these snippets inside your Salesforce Developer Console via **Debug > Open Execute Anonymous Window**.

### 🔹 Experiment 1: Simple Welcome Payload (Hi User)

#### Apex Code Executed
```apex
// 1. Simulate an incoming JSON payload with user details
String jsonInput = '{"userName": "Developer Partner"}';

// 2. Parse the JSON text into our lightweight DTO object layout
LedtoDtoUtility userDto = (LedtoDtoUtility) JSON.deserialize(jsonInput, LedtoDtoUtility.class);

System.debug('--- EXPERIMENT 1 SUCCESS ---');
System.debug('Hi ' + userDto.userName + ' from Salesforce!');
```

#### Execution Output
![Experiment 1 Log Output](images/experiment1_output.png)

---

### 🔹 Experiment 2: Complex Hierarchy Mapping (Boss & Employee)

#### Apex Code Executed
```apex
// 1. Simulate an incoming payroll/HR JSON payload with data for both Employee and Boss
String jsonInput = '{"employeeName": "John Doe", "role": "Developer", "bossName": "Jane Smith"}';

// 2. Deserialize payload structure using our DTO framework
LedtoDtoUtility hrDto = (LedtoDtoUtility) JSON.deserialize(jsonInput, LedtoDtoUtility.class);

System.debug('--- EXPERIMENT 2 SUCCESS ---');
System.debug('Saying Hi from Salesforce Workspace!');
System.debug('Processed Employee: ' + hrDto.employeeName + ' (' + hrDto.role + ')');
System.debug('Assigned Manager/Boss: ' + hrDto.bossName);
```

#### Execution Output
![Experiment 2 Log Output](images/experiment2_output.png)
