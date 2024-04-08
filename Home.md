# ### Welcome to the azurebicepproject wiki!

my-project/
│
├── main.bicep             // Orchestration file that references modules
│
├── modules/               // Folder containing all modules
│   ├── network/
│   │   ├── vnet.bicep
│   │   └── nsg.bicep
│   │
│   ├── compute/
│   │   └── vm.bicep
│   │
│   ├── data/
│   │   ├── sqlDatabase.bicep
│   │   └── storageAccount.bicep
│   │
│   └── core/
│       └── resourceGroup.bicep
│
└── parameters/            // (Optional) Folder for parameter files if needed
    └── dev.parameters.json

