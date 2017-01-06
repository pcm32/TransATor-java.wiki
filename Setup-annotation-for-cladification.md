# From FASTA alignment and Newick tree files

The first step is to create the HMMER models for the KS domains, having removed the general KS signal. For this we need the cladification tree of the KS sequences in Newick format and the FASTA alignment of those KS sequences used to create that tree. Using scripts in the PKSPredictor-core part, the following needs to be executed:

```bash
utilities/getSeparateAlignmentsPerClade.py <newickTreePath> <completeFastaAlignmentPath> <outputpath>
```