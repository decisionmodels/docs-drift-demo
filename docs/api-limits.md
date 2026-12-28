# API limits

Each key can send up to 600 requests per minute. When you exceed the limit, the API answers with HTTP 429.

List endpoints return up to 100 items per page. Use the `cursor` parameter to get the next page.
