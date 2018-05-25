We want to characterize CNVs in our WGS samples. For starters, we will do this using Lumpy ([paper](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2014-15-6-r84) and [GitHub](https://github.com/arq5x/lumpy-sv). I compiled Lumpy for use on Longleaf. The full version of `lumpy` is ready to use, but `lumpyexpress` is not compiled correctly (same as last time, it has tons of dependencies). I am modeling my work off what I did previously (cambodiaWGS [wiki](https://github.com/christianparobek/cambodiaWGS/wiki/structVariants) and [script](https://github.com/christianparobek/cambodiaWGS/blob/master/lumpy/lumpy.sh)).

The primary problem I encountered last time was a hangup with the BAM headers. The problem arose from having to merge some files. Fortunately, Molly and Zack aren't merging files (yet). Current recommendation from Lumpy creators is to align using `speedseq` (`bwa mem`, but also calculates split reads and discordants). I downloaded speedseq to `/proj/ideel/linjtlab/users/ChristianP/tripleMuts/speedseq/bin`. For some reason having trouble getting this location to autoload to my path, so as a quick fix having to `source .bash_profile` in my home directory. Also decided to use the `snakemake` framework because I already had it working and we can easily add more samples / files to it as we get more in.

Initially encountered issues where some `speedseq` would successfully align some files but fail on others. Determined it's not a `snakemake` or `python` version issue, but rather a memory issue. Not sure how much memory is actually required but assigning 4G through `slurm` often does not work while 30G seems to work well, so proceeding with 30G requests.

```
sbatch -t 10-0 --wrap "snakemake -s snalumper-jess.py --cluster 'sbatch -t 10-0 --mem 30G' --jobs 10"
## -t flag is giving 10 days 0 hrs
## --mem flag giving 30GB
``` 


