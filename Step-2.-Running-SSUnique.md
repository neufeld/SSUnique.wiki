SSUnique can run from the command prompt invoking the ``Rscript`` command calling the main script ``ssunique.R`` with ``--biom``, ``--mapping``, and ``--sequences`` arguments:

```{bash}
Rscript ssunique.R --biom sample_data/sample.biom --mapping sample_data/sample.mapping --sequences sample_data/sample_rep_set.fasta
```