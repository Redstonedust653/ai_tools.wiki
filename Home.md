Welcome to the ai_tools wiki!

ai_tools is (at the moment) a library for making markov chains, but it does have some functions that could be used in other places...

anyways, this is mainly just for messing around with a simple markov chain:

```
import ai_tools as ai

mode = 'word'
# or mode = 'char'

li:list[str]
li = ['Hi','Hello']

ngram:int 
ngram = 2

chain = ai.markov_chain('word',li,ngram)

print(chain.generate())
```