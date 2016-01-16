Arguments in favor of 'testthat' package (based on Richie Cotton's answer at [StackOverflow](http://stackoverflow.com/questions/2547447/what-is-the-current-state-of-unit-testing-support-in-the-r-language)) :
* `RUnit` and `svUnit` don't have checks for messages and warnings, nor test caching  
* `RUnit` and `svUnit` not under much development  
* `testthat` should the first choice for new projects  
One can convert RUnit tests to testthat tests using package [runittotestthat](https://github.com/richierocks/runittotestthat)  
