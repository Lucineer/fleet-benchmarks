To design a `FleetAnatomy` class in Python that maps biological systems to fleet components and performs the specified operations, we can follow these steps:

1. Define a mapping between biological systems and fleet components.
2. Implement methods to check if all systems are operational.
3. Identify vestigial organs.
4. Find missing organs.
5. Analyze a fleet configuration provided in JSON format.

Here's a complete implementation:

```python
import json

class FleetAnatomy:
    def __init__(self, fleet_config_json):
        # Define the mapping between biological systems and fleet components
        self.system_to_component = {
            'Nervous': 'A2A',
            'Immune': 'brothers-keeper',
            'Circulatory': 'token_budgets',
            'Digestive': 'context_processing'
        }
        
        # Load the fleet configuration from JSON
        self.fleet_config = json.loads(fleet_config_json)
        
        # Extract the operational components from the fleet configuration
        self.operational_components = set(self.fleet_config.get('components', []))
        
    def check_all_systems_operational(self):
        # Check if all biological systems have corresponding operational components
        for system, component in self.system_to_component.items():
            if component not in self.operational_components:
                return False
        return True

    def identify_vestigial_organs(self):
        # Identify components that exist but serve no purpose
        vestigial_organs = []
        for component in self.operational_components:
            if component not in self.system_to_component.values():
                vestigial_organs.append(component)
        return vestigial_organs

    def find_missing_organs(self):
        # Find biological systems with no fleet equivalent
        missing_organs = []
        for system, component in self.system_to_component.items():
            if component not in self.operational_components:
                missing_organs.append(system)
        return missing_organs

    def analyze_fleet(self):
        # Analyze the fleet configuration
        analysis = {
            'all_systems_operational': self.check_all_systems_operational(),
            'vestigial_organs': self.identify_vestigial_organs(),
            'missing_organs': self.find_missing_organs()
        }
        return analysis

# Example usage
fleet_config_json = '''
{
    "components": ["A2A", "token_budgets", "extra_component"]
}
'''

fleet_anatomy = FleetAnatomy(fleet_config_json)
analysis = fleet_anatomy.analyze_fleet()

print("Analysis of Fleet Configuration:")
print(json.dumps(analysis, indent=4))
```

### Explanation:

- **Mapping**: The `system_to_component` dictionary maps biological systems to fleet components.
- **Initialization**: The `__init__` method initializes the class with a JSON string representing the fleet configuration and parses it.
- **Operational Check**: The `check_all_systems_operational` method checks if all biological systems have their corresponding components operational.
- **Vestigial Organs**: The `identify_vestigial_organs` method identifies components that are operational but do not correspond to any biological system.
- **Missing Organs**: The `find_missing_organs` method identifies biological systems that do not have corresponding operational components.
- **Analysis**: The `analyze_fleet` method returns a summary of the analysis, including whether all systems are operational, any vestigial organs, and any missing organs.

This implementation provides a structured way to analyze a fleet configuration based on the specified biological system mappings.