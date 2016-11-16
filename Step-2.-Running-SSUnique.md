SSUnique can run from the command prompt invoking the ``Rscript`` command calling the main script ``ssunique.R`` with ``--biom``, ``--mapping``, and ``--sequences`` arguments:

```{bash}
Rscript ssunique.R --biom sample_data/sample.biom --mapping sample_data/sample.mapping --sequences sample_data/sample_rep_set.fasta
```

Various behaviours of SSUnique are defined in the ``ssunique_settings.R`` source file. These include taxonomic rank (default: Order), metadata category (default: all, which summarizes novelty over all metadata categories), alignment model, and the reference alignment and tree. These options can be modified to suit your specific analysis (e.g., 18S references, taxonomic resolution).