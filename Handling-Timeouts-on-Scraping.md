# Symptom
While operating Promregator you are receiving the following error message:

> Not all targets could be scraped within the current promregator.endpoint.maxProcessingTime. Consider increasing promregator.endpoint.maxProcessingTime or promregator.endpoint.threads, but mind the implications.

# Background

In **Single Endpoint Scraping mode**, Promregator is scraping its complete set of configured targets based on a thread pool. The size of the thread pool can be configured using the configuration option `promregator.endpoint.threads`. For each target a thread is allocated from the pool. The thread then prepares and sends the scraping request to the configured target. Waiting for the response (the thread does _not_ get returned to the thread pool for this), the thread also handles the processing of the result which it has retrieved from the target. All threads must have finished their processing (in total) after `promregator.endpoint.maxProcessingTime` milliseconds. Any response which is retrieved after this timeout is discarded by Promregator. This is to ensure that not too many requests are hanging (for example due to targets with a big latency) and thus could block other - healthy - scraping requests.

In **Single Target Scraping mode**, Promregator is scraping targets individually. There for each 

# Solution Alternatives