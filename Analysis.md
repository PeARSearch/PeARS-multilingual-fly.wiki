Once the Multilingual PeARS pipeline has run, it is possible to inspect its output with the script *analyze.py*. We show below various aspect of the analysis, together with example outputs from the system run on the English Wikipedia.

### Cluster analysis

The following command will get a list of the clusters retrieved by the Birch algorithm, applied on top of UMAP. Each cluster is associated with a list of keywords which characterize the encoded topic.

    python3 analyze.py clusters --lang=en

The above returns the following output:

```
## Showing cluster labels retrieved by Birch over hacked UMAP representations (training set) ##
479  clusters found:
391 arch ism ▁liberal ▁marx arian ▁enlightenment ▁individual ▁revolution ▁social ists
192 ▁symptoms ▁nerve itis ▁nervous ▁syndrome ▁muscle ▁hormone ▁occur ▁disease neur
71 ▁cluster tude ▁solar ▁radiation ax ▁earth ▁astronomical ▁universe ▁galaxy ▁gal
291 ▁alpha ▁letter ▁script ▁greek ▁syl ▁letters ▁languages ▁sound ▁represent ▁words
147 ▁myth ▁greek ▁god ology des ym us ▁hero ▁tro jan
404 ▁presidential ▁republican ▁electoral ▁election ▁roosevelt ▁vote ▁nominee ▁democratic ▁incumbent ▁candidate
55 ▁bc ▁greek ▁alexandria ▁athens ▁apollo ▁earth ▁ancient rist arch ▁myth
...
```

### UMAP vector analysis

