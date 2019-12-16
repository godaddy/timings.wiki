# TIMINGS API - USE CASE 1 - Assert Pageload Time

This use case describes the scenario of running functional UI tests of webpages, collecting navigation timing and asserting the PageLoad time (plt).

Assuming you already have the timings API up and running, you have installed and configured the timings client, you can now call the API **from within your functional test script(s)**. This example is based on Python. For other clients, refer to the installation pages.

1. Grab the "inject" code from the API [`/v2/api/cicd/injectjs`](#post-v2apicicdinjectjs)
    ```
    INJECT_CODE = PERF.injectjs(inject_type="navtiming", mark="visual_complete", strip_qs=True)
    ```
2. Execute the JavaScript from step 2 in the browser/webdriver
    ```
    TIMING = BROWSER.execute_script(INJECT_CODE)
    ```
3. Set the API parameters
    ```
    API_PARAMS = PERF.getapiparams(sla={"pageLoadTime": 3000})
    ```
    Note that you can overwrite the default Config values here! The sample config file has a pageLoadTime threshold of `2000` but we can set it to `3000` at run time.

4. Send the timing data and API parameters to the API endpoint
    ```
    API_RESP = PERF.navtiming(TIMING, API_PARAMS)
    ```
5. Analyze the result
    ```
    API_RESP['assert'] is True
    ```
    The `assert` field in the API's response tells you if the "measured" pageLoadTime was higher (=False) or lower (=True) than the SLA. You can use your preferred assertion library to pass/fail the test.

