
**Dependency Review**
[https://github.com/actions/dependency-review-action#vulnerability-severity](https://github.com/actions/dependency-review-action)

Be mindful of the "Fail-on Severity" option. I had to enable this to get the GitHub action to run. Notice the `fail-on-severity` at the end of this YAML file.

```yaml
name: 'Dependency Review'
on: [pull_request]

permissions:
  contents: read

jobs:
  dependency-review:
    runs-on: ubuntu-latest
    steps:
      - name: 'Checkout Repository'
        uses: actions/checkout@v3
      - name: 'Dependency Review'
        uses: actions/dependency-review-action@v2
        with:
          fail-on-severity: high
```

- Ref: [https://github.com/actions/dependency-review-action#vulnerability-severity](https://github.com/actions/dependency-review-action#vulnerability-severity)