Sample data for testing purposes can be found in the testing/ folder included in the repository. Currently, biom files are expected in the json format not biom 2.0 HDF5 files. To convert biom 2.0 files (HDF5) to json format see: http://biom-format.org/documentation/biom_conversion.html

Running SSUnique:
```{bash}
Rscript ssunique.R --biom sample.biom --mapping sample.mapping --sequences sample_rep_set.fasta
```