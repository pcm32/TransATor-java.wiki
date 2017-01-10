# From FASTA alignment and Newick tree files

The first step is to create the HMMER models for the KS domains. For this we need to remove the general KS signal. Requirements:

- fasta id to clade id assignment file.
- Multiple sequence alignment of all KSs in fasta format, where the sequence identifers match the fasta ids match the ones on the assignment file.

```bash
python getSeparateAlignmentsPerCladeFromDefinitionFile.py <fasta_id-clade_id-assignment-file> <complete_fasta_alignment> <outputdir> <hmmname>
```

Alternatively, we can use the cladification tree of the KS sequences in Newick format and the FASTA alignment of those KS sequences used to create that tree. Using scripts in the PKSPredictor-core part, the following needs to be executed:

```bash
utilities/getSeparateAlignmentsPerClade.py <newickTreePath> <completeFastaAlignmentPath> <outputpath>
```