# The baseline
One of the main features of this API is the ability to compare current performance against a historical baseline. It gets the baseline from ElasticSearch based on these settings/filters:

- The URL that is being tested
- A time range
- A percentile aggregation
- Other 'log' filters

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
Example of the special "_match_log_" key:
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
      "_match_log_": ['team', 'browser']
    }
  }
}
```

In this example, the API will build a query that will grab all the records:
- created in the last 7 days
- that **_exactly_** match the current URL
- where `log.team` = "TEST TEAM"
- where `log.browser` = "Chrome"

