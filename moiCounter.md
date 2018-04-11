Nick is now using the [`moimix`](https://bahlolab.github.io/moimix/) package for R to estimate MOI. This implements both Fws as well as by fitting a binomix function to the B-allele frequencies.

Took quite a while to get all the dependencies for `moimix` loaded (currently lives on GitHub).

Then read through some simple [usage examples](https://bahlolab.github.io/moimix/vignettes/introduction.html).

Molly was getting different variants passing filter when she trimmed vs no-trimmed prior to `bwa-mem`. Stick with trimming since that's what she's been doing all along.

For whatever reason the VCF -> GDS step is crashing when I keep the files on the server and run R locally. So bringing the files local for now.

Compared Fws calculated from Molly's trimmed vs untrimmed pipeline. Overall good agreement between values... if you eyeball a scatter plot it's a pretty much straight line. However, when you zoom into 0.95 region, many "clonal" samples from the trimmed dataset would have been called "multiclonal" in the untrimmed dataset. So very sensitive around this region.