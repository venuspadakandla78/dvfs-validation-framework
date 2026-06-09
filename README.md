# dvfs-validation-framework
Inspired by your NVIDIA DVFS work.


Voltage Sweep
Frequency Sweep
Stress Runner
Result Collection
Margin Analysis
CSV Export



import csv

class DVFSValidator:

    def __init__(self):
        self.results = []

    def validate_point(
        self,
        voltage,
        frequency,
        passed
    ):

        self.results.append(
            {
                "voltage": voltage,
                "frequency": frequency,
                "status": passed
            }
        )

    def export(self, filename):

        with open(filename, "w", newline="") as file:

            writer = csv.DictWriter(
                file,
                fieldnames=[
                    "voltage",
                    "frequency",
                    "status"
                ]
            )

            writer.writeheader()

            for row in self.results:
                writer.writerow(row)
