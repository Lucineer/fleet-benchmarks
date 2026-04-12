To design the financial system for a tender that buys compute wholesale, allocates to agents, and charges back, we can break down the solution into several classes and functions. Here's a complete working Python code implementation:

```python
class TenderBalanceSheet:
    def __init__(self):
        self.assets = 0.0
        self.liabilities = 0.0
        self.equity = 0.0

    def update_assets(self, amount):
        self.assets += amount

    def update_liabilities(self, amount):
        self.liabilities += amount

    def calculate_equity(self):
        self.equity = self.assets - self.liabilities

    def __str__(self):
        return (f"Assets: {self.assets:.2f}, "
                f"Liabilities: {self.liabilities:.2f}, "
                f"Equity: {self.equity:.2f}")


class TenderPricer:
    def __init__(self, base_cost):
        self.base_cost = base_cost

    def compute_price(self, risk_premium):
        margin = 0.15
        price = self.base_cost * (1 + margin + risk_premium)
        return price


class TenderHedger:
    def __init__(self):
        self.pre_bought_capacity = 0.0

    def pre_buy_capacity(self, capacity, price):
        cost = capacity * price
        self.pre_bought_capacity += capacity
        return cost

    def get_available_capacity(self):
        return self.pre_bought_capacity


class TenderSystem:
    def __init__(self, base_cost):
        self.balance_sheet = TenderBalanceSheet()
        self.pricer = TenderPricer(base_cost)
        self.hedger = TenderHedger()

    def prebuy_compute(self, capacity, risk_premium):
        price = self.pricer.compute_price(risk_premium)
        cost = self.hedger.pre_buy_capacity(capacity, price)
        self.balance_sheet.update_assets(-cost)

    def allocate_compute(self, agent_id, capacity, risk_premium):
        price = self.pricer.compute_price(risk_premium)
        cost = capacity * price
        self.balance_sheet.update_liabilities(cost)

    def charge_back(self, agent_id, capacity, risk_premium):
        price = self.pricer.compute_price(risk_premium)
        revenue = capacity * price
        self.balance_sheet.update_assets(revenue)
        self.balance_sheet.update_liabilities(-self.balance_sheet.liabilities)

    def generate_daily_pnl_report(self):
        self.balance_sheet.calculate_equity()
        return str(self.balance_sheet)


# Example usage
base_cost = 100.0  # Base cost per unit of compute
risk_premium = 0.05  # 5% risk premium

tender_system = TenderSystem(base_cost)

# Pre-buy compute capacity
tender_system.prebuy_compute(capacity=100, risk_premium=risk_premium)

# Allocate compute to an agent
tender_system.allocate_compute(agent_id=1, capacity=50, risk_premium=risk_premium)

# Charge back the agent
tender_system.charge_back(agent_id=1, capacity=50, risk_premium=risk_premium)

# Generate and print the daily P&L report
print(tender_system.generate_daily_pnl_report())
```

### Explanation:

1. **TenderBalanceSheet**: Manages the tender's financial state with assets, liabilities, and equity. It updates these values and calculates equity.

2. **TenderPricer**: Computes the price of compute based on a base cost, a fixed margin of 15%, and a risk premium.

3. **TenderHedger**: Handles pre-buying compute capacity. It tracks the pre-bought capacity and calculates the cost of pre-purchased compute.

4. **TenderSystem**: Integrates the balance sheet, pricer, and hedger. It manages operations like pre-buying compute, allocating it to agents, charging back agents, and generating a daily profit and loss report.

This code provides a basic framework for managing the financial operations of a tender system. You can expand it further based on specific requirements or additional features.