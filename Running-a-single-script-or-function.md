# Running a script

To run a single script (a.k.a. code snippet) on OpenCPU we post it to the `base::identity` function:

```bash
curl https://public.opencpu.org/ocpu/library/base/R/identity -d 'x=function(x, n){return(x^n)}'
```

The above command is equivalent to calling `base::identity(x = function(x, n){return(x^n)})` in R.