# Task 02 - Database Search and Annotation

## Query
Query sequence is a 420 bp partial sequence from E. coli K-12 MG1655 (NC_000913.3). File: query.fasta

## Database and Tool Used
- Database: NCBI Nucleotide (nt) / NCBI BLAST
- Tool: BLASTN (Nucleotide BLAST)
- Website: blast.ncbi.nlm.nih.gov

## Search Parameters
- Program: blastn
- Database: nt
- Query length: 420 bp
- Expect threshold (E-value): 10
- Word size: 11
- Match/Mismatch scores: 2 / -3
- Gap costs: Existence 5, Extension 2
- Max target sequences: 100
- Organism filter: None

## Results Summary
Total hits: 100 sequences found. Top 5 hits are in annotation_table.csv and blast_output.txt
Best hit is Escherichia coli K-12 MG1655 with 100% identity, E-value 0.0, 100% query coverage. This confirms the query belongs to E. coli K-12.

## Interpretation
- High identity (>99%) + E-value 0.0 + high coverage means same species / same strain.
- 98-99% hits are other E. coli strains - close relatives.
- 97% hit is Shigella - same family Enterobacteriaceae, so expected.
- Low E-value means hit is not by chance. High E-value would mean weak / random match.

## Files in this Repo
- query.fasta - Query sequence used for search
- search_parameters.txt - Full parameters used
- blast_output.txt - Top BLAST hits in tabular form
- annotation_table.csv - Annotation table of best matches
