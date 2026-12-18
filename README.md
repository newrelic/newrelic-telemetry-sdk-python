<a href="https://docs.newrelic.com/docs/licenses/open-source/oss-category/#community-project"><picture>
<source media="(prefers-color-scheme: dark)" srcset="https://github.com/newrelic/opensource-website/raw/main/src/images/categories/dark/Community_Project.png">
<source media="(prefers-color-scheme: light)" srcset="https://github.com/newrelic/opensource-website/raw/main/src/images/categories/Community_Project.png">
<img alt="New Relic Open Source community project banner." src="https://github.com/newrelic/opensource-website/raw/main/src/images/categories/Community_Project.png">
</picture></a>

# New Relic Telemetry SDK

[![Docs](https://img.shields.io/badge/docs-available-brightgreen.svg)](https://newrelic.github.io/newrelic-telemetry-sdk-python/)
[![GitHub release](https://img.shields.io/github/v/release/newrelic/newrelic-telemetry-sdk-python?sort=semver)](https://github.com/newrelic/newrelic-telemetry-sdk-python/releases)
[![image](https://img.shields.io/pypi/v/newrelic-telemetry-sdk.svg)](https://pypi.python.org/pypi/newrelic-telemetry-sdk)
[![image](https://img.shields.io/pypi/pyversions/newrelic-telemetry-sdk.svg)](https://pypi.python.org/pypi/newrelic-telemetry-sdk)
[![PyPI Downloads](https://static.pepy.tech/personalized-badge/newrelic-telemetry-sdk?period=total&units=INTERNATIONAL_SYSTEM&left_color=BLACK&right_color=GREEN&left_text=Downloads)](https://pepy.tech/projects/newrelic-telemetry-sdk)

[![Tests](https://github.com/newrelic/newrelic-telemetry-sdk-python/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/newrelic/newrelic-telemetry-sdk-python/actions/workflows/tests.yml)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![MegaLinter](https://github.com/newrelic/newrelic-telemetry-sdk-python/actions/workflows/mega-linter.yml/badge.svg?branch=main)](https://github.com/newrelic/newrelic-telemetry-sdk-python/actions/workflows/mega-linter.yml)
[![codecov](https://codecov.io/gh/newrelic/newrelic-telemetry-sdk-python/branch/main/graph/badge.svg)](https://codecov.io/gh/newrelic/newrelic-telemetry-sdk-python)
[![Secured with Trivy](https://img.shields.io/badge/Trivy-secured-green)](https://github.com/aquasecurity/trivy)

[newrelic-telemetry-sdk-python](https://docs.newrelic.com/docs/data-ingest-apis/get-data-new-relic/new-relic-sdks/telemetry-sdks-send-custom-telemetry-data-new-relic) provides a Python library for sending data into [New Relic](https://newrelic.com) using the Python [urllib3](https://urllib3.readthedocs.io) library.

See dimensional [metrics](https://docs.newrelic.com/docs/data-ingest-apis/get-data-new-relic/metric-api/introduction-metric-api#find-data),
[events](https://docs.newrelic.com/docs/insights/insights-data-sources/custom-data/introduction-event-api#find-data),
[logs](https://docs.newrelic.com/docs/logs/log-management/ui-data/explore-your-data-log-analytics), and
[spans/traces](https://docs.newrelic.com/docs/understand-dependencies/distributed-tracing/trace-api/introduction-trace-api#view-data)
in New Relic, without having to use an agent!

## Installing newrelic_telemetry_sdk

To start, the `newrelic-telemetry-sdk` package must be installed. To install through pip:

``` bash
pip install newrelic-telemetry-sdk
```

If that fails, download the library from its GitHub page and install it using:

``` bash
python setup.py install
```

## Reporting your first metric

There are 3 different types of metrics:

- GaugeMetric
- CountMetric
- SummaryMetric

### Metric descriptions

| Metric type | Interval required | Description | Example |
| ---- | ---- | ---- | ---- |
| Gauge | No | A single value at a single point in time. | Room Temperature. |
| Count | Yes | Track the total number of occurrences of an event. | Number of errors that have occurred. |
| Summary | Yes | Track count, sum, min, and max values over time. | The summarized duration of 100 HTTP requests. |

### Example

The example code assumes you've set the following environment variables:

- `NEW_RELIC_LICENSE_KEY`

``` python
import os
import time
from newrelic_telemetry_sdk import GaugeMetric, CountMetric, SummaryMetric, MetricClient

metric_client = MetricClient(os.environ["NEW_RELIC_LICENSE_KEY"])

temperature = GaugeMetric("temperature", 78.6, {"units": "Farenheit"})

# Record that there have been 5 errors in the last 2 seconds
errors = CountMetric(name="errors", value=5, interval_ms=2000)

# Record a summary of 10 response times over the last 2 seconds
summary = SummaryMetric("responses", count=10, min=0.2, max=0.5, sum=4.7, interval_ms=2000)

batch = [temperature, errors, summary]
response = metric_client.send_batch(batch)
response.raise_for_status()
print("Sent metrics successfully!")
```

## Reporting your first event

Events represent a record of something that has occurred on a system being monitored. The example code assumes you've set the following environment variables:

- `NEW_RELIC_LICENSE_KEY`

``` python
import os
import time
from newrelic_telemetry_sdk import Event, EventClient

# Record that a rate limit has been applied to an endpoint for an account
event = Event("RateLimit", {"path": "/v1/endpoint", "accountId": 1000, "rejectRatio": 0.1})

event_client = EventClient(os.environ["NEW_RELIC_LICENSE_KEY"])
response = event_client.send(event)
response.raise_for_status()
print("Event sent successfully!")
```

## Reporting your first log message

Log messages are generated by applications, usually via the Python logging module. These messages are used to audit and diagnose issues with an operating application. The example code assumes you've set the following environment variables:

- `NEW_RELIC_LICENSE_KEY`

``` python
import os

from newrelic_telemetry_sdk import Log, LogClient

log = Log("Hello World!")

log_client = LogClient(os.environ["NEW_RELIC_LICENSE_KEY"])
response = log_client.send(log)
response.raise_for_status()
print("Log sent successfully!")
```

## Reporting your first span

Spans provide an easy way to time components of your code. The example code assumes you've set the following environment variables:

- `NEW_RELIC_LICENSE_KEY`

``` python
import os
import time
from newrelic_telemetry_sdk import Span, SpanClient

with Span(name="sleep") as span:
    time.sleep(0.5)

span_client = SpanClient(os.environ["NEW_RELIC_LICENSE_KEY"])
response = span_client.send(span)
response.raise_for_status()
print("Span sleep sent successfully!")
```

## Find and use data

Tips on how to find and query your data in New Relic:

- [Find metric data](https://docs.newrelic.com/docs/data-ingest-apis/get-data-new-relic/metric-api/introduction-metric-api#find-data)
- [Find event data](https://docs.newrelic.com/docs/insights/insights-data-sources/custom-data/introduction-event-api#find-data)
- [Find log data](https://docs.newrelic.com/docs/logs/log-management/ui-data/explore-your-data-log-analytics)
- [Find trace/span data](https://docs.newrelic.com/docs/understand-dependencies/distributed-tracing/trace-api/introduction-trace-api#view-data)

For general querying information, see:

- [Query New Relic data](https://docs.newrelic.com/docs/using-new-relic/data/understand-data/query-new-relic-data)
- [Intro to NRQL](https://docs.newrelic.com/docs/query-data/nrql-new-relic-query-language/getting-started/introduction-nrql)

## Limitations

The New Relic Telemetry APIs are rate limited. Please reference the documentation for [New Relic Metrics API](https://docs.newrelic.com/docs/introduction-new-relic-metric-api) and [New Relic Trace API requirements and limits](https://docs.newrelic.com/docs/apm/distributed-tracing/trace-api/trace-api-general-requirements-limits) on the specifics of the rate limits.
