# The baseline
One of the main features of this API is the ability to compare current performance against a historical baseline. It gets the baseline from ElasticSearch based on these settings/filters:

- The URL that is being tested (or a wildcard, if `baseline.searchUrl` is used)
- A time range (`baseline.days`)
- A percentile aggregation (`baseline.perc`)
- Extra padding (`baseline.padding`)
- Other 'log' filters (`baseline.incl`)

Below is an example of the baseline at work! You can see the actual performance, the baseline, the extra padding and ultimately the threshold that the API uses to set the `assert` field to `true` or `false`:


[[https://github.com/godaddy/timings/blob/master/public/img/timings_baseline.png|alt=the baseline at work]]


This example does not show the "flat SLA" because it was not used as a threshold. It will eventually _become_ the threshold if the actual performance would regress enough! The API will always know both values (**baseline+padding** and **flat sla**) but will use the lowest of those two as the threshold.

## The parameter
Whenever a client calls the [`navtiming|usertiming|apitiming`] endpoint of the API, they have the option to include the `baseline` key in the POST body. The key looks like this:

```
{
  baseline: {
    days: 7,
    perc: 75,
    padding: 1.2,
    searchUrl: "some*wildcard*string*",
    incl: {
      key: "value"
    },
    excl: {
      key: "value"
    }
  }
}
```

## Sub-keys explained
Let's go a little deeper into each of the baseline sub-keys:

|parameter|explanation|
|-|-|
|days|This is the number of days, counted back from the current day/time|
|perc|This is the percentile aggregation. The default is 75 which is generally a pretty good statistical number|
|padding|This is a multiplier that adds some extra 'wiggle room' on top of the baseline. It helps prevent 'false alarms'|
|searchUrl|This can be useful when you are dealing with dynamic URLs. The wildcard entered here will be used to query ElasticSearch for all URLs that match it|
|incl|This is an extra 'include' filter for the ElasticSearch query - see below|
|excl|This is an extra 'exclude' filter for the ElasticSearch query - see below|

### Include/exclude filters
The include/exclude filters are related to another POST body key that is included in the call, namely the `log` parameter which normally has information about the test, such as the browser, the target environment, etc.

It is important that a baseline is collected based on the current test conditions. This can be done through the include/exclude parameters. Below are some examples:

---
Example of a specific log _include_:
```
{
  ...
  log: {
    browser: "Chrome",
    team: "TEST TEAM",
    build: 2394
  },
  baseline: {
    days: 14,
    perc: 75,
    padding: 1.2,
    searchUrl: "*.testsite.com*article*
    incl: {
      "browser": "Chrome"
    }
  }
}
```

In this example, the API will build a query that will grab all the records:
- created in the last 14 days
- with URLs that match the `*testsite.com*article*` wildcard
- where `log.browser` = "Chrome"

---
Example of the special `"_log_"` value in the `baseline.incl.browser` key:
```
{
  ...
  log: {
    browser: "Chrome",
    team: "TEST TEAM",
    build: 2394
  },
  baseline: {
    days: 7,
    perc: 75,
    padding: 1.2,
    incl: {
      "browser": "_log_"
    }
  }
}
```

In this example, the API will build a query that will grab all the records:
- created in the last 7 days
- that **_exactly_** match the current URL
- where `log.browser` = "Chrome"
  - the value "Chrome" is copied from the value submitted in the `log.browser` object

