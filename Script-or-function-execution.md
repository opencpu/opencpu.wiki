# Scripts and functions

A common question by people getting started with OpenCPU is how do run a simple script. The advise is usually to convert the script to a function, put it in an R package and install it on the server. However sometimes you really just want to run a script, so here is how to do that.

## Script with no arguments

To run a single script (a.k.a. code snippet) on OpenCPU we can post it to the `base::identity` function. OpenCPU automatically detects if the argument is R code and runs it as such:

```bash
curl https://public.opencpu.org/ocpu/library/base/R/identity-d 'x=foo <- 123; bar <- 456; foo + bar'
```

Note that you might need to manually URL-encode parameters when using curl. If successful, this call returns a key specifying the URL where we can GET the output. Alternatively, by postfixing the URL with `/json` we get the result directly back in JSON format:

```bash
curl https://public.opencpu.org/ocpu/library/base/R/identity/json -d 'x=foo <- 123; bar <- 456; foo + bar'
```

## Functions

If you need to pass parameters to your script, you need to use a function (a function is a script with arguments). To run a function a single time we can use the `base::do.call` function, for example:

```bash
curl https://public.opencpu.org/ocpu/library/base/R/do.call/json -d 'what=function(x, n){return(x^n)}&args={"x" : [1,2,3,4], "n":2}'
```

Another method is to store a function in the temporary directly and call it with a subsequent call. For example

```bash
curl -v https://public.opencpu.org/ocpu/library/base/R/identity -d 'x={myfun <- function(x, n){return(x^n)}}'
```

The function is now stored in the URL that was returned in the `Location` header. We can now call it:

```bash
curl https://public.opencpu.org/ocpu/tmp/x0b5eedcc87/R/myfun/json -d 'x=[4,5,6]&n=3'
```

Or alternatively with JSON data:

```bash
curl https://public.opencpu.org/ocpu/tmp/x0b5eedcc87/R/myfun/json -H "Content-Type: application/json" -d '{"x":[4,5,6], "n":3}'
```