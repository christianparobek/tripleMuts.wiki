For identifying SNPs, I've first got to get snpEff up and working.

### Building a snpEff database
snpEff is now a module on Longleaf (`module add snpeff`). I don't think that the Pf3d7 Sanger genome that Nick / Molly have been using is a pre-built snpEff database, so building my own. Going to store it at `/proj/ideel/linjtlab/users/ChristianP/tripleMuts/snpEff` for now. Set up a file structure in the `snpEff` folder as below, where `genes.gff` is a symlink. You can see that the `build` command  produces the `snpEffectPredictor.bin`.

```
[prchrist@b1025 snpEff]$ tree
.
├── data
│   └── Pf3d7
│       ├── genes.gff -> /proj/ideel/resources/genomes/Pfalciparum/info/gff/Pf3d7.gff
└── snpEffect.config

[prchrist@b1025 snpEff]$ snpEff build -c snpEffect.config -gff3 -v Pf3d7

[prchrist@b1025 snpEff]$ tree
.
├── data
│   └── Pf3d7
│       ├── genes.gff -> /proj/ideel/resources/genomes/Pfalciparum/info/gff/Pf3d7.gff
│       └── snpEffectPredictor.bin
└── snpEffect.config
```

### Annotating VCFs
Building an annotating pipeline at `tripleMuts/snpFinder`. CRT is PF3D7_0709100, and we're looking for F145I, which can be found in the annotated VCFs as Phe145Ile, and at genomic position 404010.