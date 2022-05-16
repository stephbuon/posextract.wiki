python -m posextractor.posextract "What if we used macrobiotics to synthesize carbohydrates and amino acids, using solar energy, and inject it into the veins?" output.csv

This is a loaded, complicated sentence.

Right now we get the triples:

we-use-macrobiotic
we-synthesize-carbohydrates
we-use-energy

We should also get these triples. I am not sure there's a good way to get these triples.

We-synthesize-amino acids
We-inject-it
We-inject-into-vein 
Macrobiotic-synthesize-carbohydrates
Macrobiotic-synthesize-avids





python -m posextractor.posextract "Which car did you say that Mary wanted to buy" output.csv

The sentence "Which car did you say that Mary wanted to buy" features leftward syntactic movement, where the object "car" comes before subjects and objects.

We should extract "mary wanted car"

The head of the subject "Mary" is the verb is "wanted," and the head of the object car is also "wanted."
