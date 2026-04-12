Creating a "fractal bottleneck detector" involves collecting latency data at various levels of a system, analyzing this data for self-similar patterns using autocorrelation, and identifying the lowest level where intervention can resolve performance issues. We'll create a `FractalBottleneckDetector` class to encapsulate this functionality. This example will simulate data collection and analysis since we can't interact with real HTTP requests, models, agents, or fleets using only the standard library and `psutil`.

```python
import time
import random
import statistics
import psutil
from collections import defaultdict
from itertools import islice

class FractalBottleneckDetector:
    def __init__(self):
        self.latency_data = defaultdict(list)
        self.levels = ['HTTP', 'Model', 'Agent', 'Fleet']

    def collect_latency_data(self, level, latency):
        """Simulate collecting latency data at a given level."""
        self.latency_data[level].append(latency)

    def simulate_latency(self):
        """Simulate latency data collection for demonstration purposes."""
        for _ in range(100):
            for level in self.levels:
                # Simulate latency with some randomness
                latency = random.uniform(0.1, 1.0) * (1 + 0.5 * random.choice([0, 1]))
                self.collect_latency_data(level, latency)
            time.sleep(0.01)  # Simulate time between requests

    def autocorrelation(self, data, lag=1):
        """Compute the autocorrelation of the data with a given lag."""
        n = len(data)
        mean = statistics.mean(data)
        c0 = sum((x - mean) ** 2 for x in data) / n
        if c0 == 0:
            return 0
        return sum((data[i] - mean) * (data[i + lag] - mean) for i in range(n - lag)) / ((n - lag) * c0)

    def detect_bottleneck(self):
        """Analyze latency data to detect self-similar performance problems."""
        for level in self.levels:
            data = self.latency_data[level]
            if len(data) < 10:
                continue  # Not enough data to analyze

            # Check for self-similarity using autocorrelation
            for lag in range(1, 5):
                corr = self.autocorrelation(data, lag)
                if abs(corr) > 0.5:  # Threshold for significant self-similarity
                    return level, corr

        return None, None

    def report(self):
        """Run the detector and report findings with recommended actions."""
        self.simulate_latency()
        level, corr = self.detect_bottleneck()

        if level:
            print(f"Bottleneck detected at level: {level}")
            print(f"Autocorrelation: {corr:.2f}")
            print("Recommended action: Optimize or scale the {level} layer.")
        else:
            print("No significant bottlenecks detected.")

# Example usage
detector = FractalBottleneckDetector()
detector.report()
```

### Explanation:

1. **Data Collection**: The `collect_latency_data` method simulates collecting latency data at different levels. The `simulate_latency` method generates random latency values for each level to mimic real-world data collection.

2. **Autocorrelation**: The `autocorrelation` method calculates the autocorrelation of latency data for a given lag. This helps identify self-similar patterns in the data.

3. **Bottleneck Detection**: The `detect_bottleneck` method analyzes the latency data for each level. It checks for significant autocorrelation, which indicates self-similar performance problems.

4. **Reporting**: The `report` method runs the simulation, detects bottlenecks, and prints recommendations based on the findings.

This code is a simplified simulation and should be adapted to collect real latency data and perform more sophisticated analysis in a production environment.