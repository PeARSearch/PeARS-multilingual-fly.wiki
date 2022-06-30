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

Finally, it is possible to inspect nearest neighbours of documents using their binary hashes. In this case, similarity is computed using hamming distance, making the computation particularly efficient. Again, we show examples of neighbours computed over the English Wikipedia, with hashes of 256 bits:

```
0 anarchism
[('nationalism', 0.9765625), ('political philosophy', 0.9765625), ('david hume', 0.9765625), ('gustave de molinari', 0.9765625), ('francis bacon', 0.9765625), ('critical philosophy', 0.9765625), ('logical positivism', 0.9765625), ('immanuel kant', 0.9765625), ('argument from morality', 0.9765625), ('max weber', 0.9765625), ('conservatism', 0.9765625), ('applied ethics', 0.9765625), ('ayn rand', 0.9765625), ('declaration of the rights of man and of the citizen', 0.984375), ('egalitarianism', 0.984375), ('individualist anarchism', 0.984375), ('anarcho-capitalism', 0.984375), ('individualism', 0.984375), ('justice', 0.984375), ('anarchism', 1.0)]
1 autism
[('disease', 0.96875), ('lafora disease', 0.96875), ('carbamazepine', 0.96875), ('fugue state', 0.96875), ('dyslexia', 0.96875), ('genetic disorder', 0.96875), ('cerebral arteriovenous malformation', 0.9765625), ('duesberg hypothesis', 0.96875), ('homeopathy', 0.96875), ('cognitive behavioral therapy', 0.9765625), ('hypnosis', 0.96875), ('bipolar disorder', 0.96875), ('major depressive disorder', 0.9765625), ('epilepsy', 0.9765625), ('autism', 1.0), ('catatonia', 0.9765625), ('migraine', 0.9765625), ('down syndrome', 0.984375), ('mania', 0.9765625), ('dementia praecox', 0.9765625)]
2 albedo
[('cosmic microwave background', 0.9765625), ('parallax', 0.9765625), ('interstellar cloud', 0.9765625), ('microphotonics', 0.984375), ('wave interference', 0.984375), ('big bang', 0.9765625), ('diffraction', 0.9765625), ('orbital resonance', 0.9765625), ('gravitational redshift', 0.9765625), ("olbers' paradox", 0.9765625), ('mirror', 0.984375), ('abbe number', 0.9765625), ('m81 group', 0.9765625), ('ionosphere', 0.9765625), ('kennelly-heaviside layer', 0.984375), ('infrared', 0.984375), ('albedo', 1.0), ('ozone layer', 0.984375), ('fluorescence', 0.9765625), ('dipole', 0.984375)]
3 a
[('latin phonology and orthography', 0.9765625), ('g', 0.9765625), ('d', 0.9765625), ('international phonetic alphabet', 0.9765625), ('delta (letter)', 0.9765625), ('epsilon', 0.9765625), ('m', 0.984375), ('n', 0.9765625), ('daoism-taoism romanization issue', 0.9765625), ('digamma', 0.9765625), ('consonant', 0.984375), ('iota', 0.984375), ('mater lectionis', 1.0), ('eta', 1.0), ('gamma', 0.9921875), ('alpha', 0.984375), ('o', 0.9921875), ('abjad', 0.984375), ('a', 1.0), ('f', 0.9921875)]
4 alabama
[('columbus, ohio', 0.96875), ('counties of ireland', 0.9765625), ('missouri', 0.9765625), ('andrew jackson', 0.9765625), ('louisiana purchase', 0.9765625), ('lincoln, nebraska', 0.984375), ('history of jamaica', 0.9765625), ('list of governors of michigan', 0.9765625), ('black death', 0.9765625), ('arkansas', 0.9765625), ('mobile, alabama', 0.984375), ('great famine (ireland)', 0.9765625), ('new hampshire', 0.9765625), ('history of the democratic republic of the congo', 0.9765625), ('fort wayne, indiana', 0.9765625), ('articles of confederation', 0.9765625), ('kansas', 0.984375), ('alabama', 1.0), ('maine', 0.9765625), ('kansas-nebraska act', 0.984375)]
```