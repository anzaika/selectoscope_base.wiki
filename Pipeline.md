# Pipeline
This is a brief description of how pipeline should work.

## Alignment & filtering procedures
### Mafft + filter poorly aligned residues (default)
Description: Multiple sequence alignment using mafft, guidance2 & mcoffee. Poorly aligned regiones are masked.

1. Run MaxAlign
    * Replace 'X' amino acids by gaps '-' in all sequences for this step
    * Show warning if MaxAlign finds short sequences that disrupt the alignment
2. Align sequences with mafft + new option
    * Isolation of non-homologous regions
3. Compute MCoffee scores on the mafft alignment
    * ```t_coffee -infile $msa_filename -method mafftgins_msa, muscle_msa, kalign_msa, t_coffee_msa -score -output score_ascii -cache=no -outorder input  >/dev/null 2>&1```
4. Replace residues with low score (< 8, from 0 to 7; and keep from 8 to 9) by 'x' (in lowercase for distinction with original X/undefined bases)
5. Compute Guidance scores on the mafft alignment
   * The following code should  be translated into guidance2:
```guidance.pl  --seqFile $msa_filename.unaligned  --program GUIDANCE  --msaProgram $Guidance_aligner  --seqType aa  --MSA_Param \\\\-\\\\-allowshift  --outOrder as_input  --proc_num 1  --outdir /tmp/$msa_filename.GUIDANCE``
6. Replace residues with low score (≤ 0.93) by 'x'
7. Merge MCoffee and Guidance scores
8. Map masking on related nucleotide MSA
9. Mask stop-codons (and show warning)
10. TrimAl removes columns with less than 4 residues

### Mafft + filter poorly aligned residues and sequences
Description: Multiple sequence alignment using mafft, guidance2 & mcoffee. Poorly aligned regiones are masked. Poorly aligned sequences are removed from the analysis. This is especially useful for batch processing.

Same as previous, but on step 1 remove short sequences instead of showing warning

### Align with mafft, no filtering
Description: Multiple sequence alignment using mafft. No filtering of poorly aligned regions is performed.

1. Run MaxAlign
    * Replace 'X' amino acids by gaps '-' in all sequences for this step
    * Show warning if MaxAlign finds short sequences that disrupt the alignment
2. Align with mafft + new option

### Don't align, sequences are already aligned
Description: Input fasta is treated as aligned. No sequence alignment of filtering is performed.

## Phylogenetic tree reconstruction
### phyml GTR+Gamma, aBayes branch support (default)
1. `phyml --model GTR`

### phyml GTR+Gamma with 100 bootstrap
1. `phyml --model GTR --bootstrap 100`

### I have a tree
A phylogenetic tree is provided.


## Preparation step (hidden from a user)
1. Check that all the names are the same in the tree and alignment.
2. Remove all the NA-only, gap-only columns
3. Rename all the sequences 
4. Check some things ? (i.e. > 1 sequences, < 6 warning, at least one non-synonymous substitution)

## Positive selection analysis
### fastcodeml all non-terminal branches (default)
Terminal branches usually have less power and more likely to cause false positives as a consequences of sequencing error.

1. M0-model to estimate branch lengths.
2. Test every non-terminal branches, no branch length optimization)

### fastcodeml all the branches

1. M0-model to estimate branch lengths.
2. Test every non-terminal branch (no branch length optimization)

### fastcodeml with branch-length optimization (slower)

1. Test every branch with fastcodeml (with branch length optimization)

### HYPHY MEME

### Godon branch-site + gamma