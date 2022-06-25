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

The following command provides two different outputs. 

        python3 analyze.py umap --lang=en

The first output shows the distribution of documents across clusters in a single, randomly chosen, Wiki dump file. Here is a truncated example for the English Wikipedia:

```
## Showing distribution of articles across clusters (UMAP representations) ##

 391 ['anarchism', 'ayn rand', 'anarcho-capitalism', 'austrian school', 'adam smith', 'conservatism', 'classical liberalism' ...]
 190 ['ascii', 'analog signal', 'amplitude modulation', 'audio signal processing', 'analog television', 'amplifier figures of merit'...] 
 299 ['animation', 'american shot', 'auguste and louis lumière', 'cutaway (filmmaking)', 'crane shot', 'computer animation' ...]
 250 ['andre agassi', 'anna kournikova', 'björn borg', 'lleyton hewitt', 'martina hingis', 'pat rafter', 'tennis', 'tennis court'...]
 440 ['austroasiatic languages', 'country', 'khmer language', 'homeland', 'hausa language', 'irredentism', 'korean language' ...]
 215 ['andorra', 'austrian german', 'park güell', 'alemanni', 'alicante', 'adam of bremen', 'aeclanum', 'abdera, thrace' ...]
 283 ['arithmetic mean', 'analysis of variance', 'algorithms for calculating variance', 'arithmetic–geometric mean' ...]
 ... 
```

The second output shows some nearest neighbours for a document query:

```
## Showing articles similar to some query (UMAP representations) ##
0 anarchism
['libertarian socialism', 'francis bacon', 'justice', 'john stuart mill', 'friedrich nietzsche', 
'max weber', 'individualism', 'individualist anarchism', 'political philosophy', 'anarchism']

1 autism
['cerebral arteriovenous malformation', 'disease', 'bipolar disorder', 'major depressive disorder', 
'paroxysmal attack', 'paralysis', 'mania', 'autism', 'arteriovenous malformation', 'epilepsy']

2 albedo
['christian doppler', 'open cluster', 'kennelly–heaviside layer', 'infrared', 'color temperature', 
'ionosphere', 'ozone layer', 'albedo', 'luminance', 'interstellar cloud']

3 a
['mater lectionis', 'alpha', 'iota', 'f', 'a', 'eta', 'd', 'o', 'gamma', 'g']

4 alabama
['louisiana purchase', 'kansas', 'kentucky', 'arkansas', 'connecticut', 'missouri', 'confederate states of america', 
'kansas–nebraska act', 'alabama', 'nashville, tennessee']

5 achilles
['ares', 'hector', 'jason', 'laocoön', 'cassandra', 'hercules', 'hero', 'actaeon', 'andromeda (mythology)', 'achilles']

```

### Fruit Fly analysis

