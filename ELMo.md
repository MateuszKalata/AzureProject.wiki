
![Elmo](https://cdn.analyticsvidhya.com/wp-content/uploads/2019/03/elmo-2078481_1280-300x200.jpg)

***
# Czym jest ELMo?

Tradycyjne podejście jak word2vec czy GLoVe przypisuje wyrazowi wektor. Czyli każde słowo ma odpowiadający mu wektor.

ELMo uwzględnia kontekst słowa. A więc słowo zawiera wiele wektorów które zależą od kontekstu. Cz←li Elmo jest sposobem repreznetacji semantycznej słowa/zdania.

Ktoś wykorzystywał ELMo do oceny czy tekst jest pozytywny czy negatywny. Zbiór treningowy wyglądał następująco:

| id | label | tweet                                                                                                                                                                                                                                                               |
|----|-------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1  | 0     | #fingerprint #Pregnancy Test https://goo.gl/h1MfQV #android #apps #beautiful #cute #health #igers #iphoneonly #iphonesia #iphone                                                                                                                                    |
| 2  | 0     | Finally a transparant silicon case ^^ Thanks to my uncle :) #yay #Sony #Xperia #S #sonyexperias… http://instagram.com/p/YGEt5JC6JM/                                                                                                                                 |
| 3  | 0     | We love this! Would you go? #talk #makememories #unplug #relax #iphone #smartphone #wifi #connect... http://fb.me/6N3LsUpCu                                                                                                                                         |
| 4  | 0     | I'm wired I know I'm George I was made that way                                                                                                                                                                                                                     |
| 5  | 1     | What amazing service! Apple won't even talk to me about a question I have unless I pay them $19.95 for their stupid support!                                                                                                                                        |
| 6  | 1     | iPhone software update fucked up my phone big time Stupid iPhones                                                                                                                                                                                                   |
...


W jaki sposób przełożyć to na nasz problem? U nas problem nie jest bianarny.

# Dostępne rozwiązanie z wytrenowanym modelem
Możemy zaimportować simple-elmo, z przetronowanymi modelami nauczonymi na różnych korpusach ([https://pypi.org/project/simple-elmo/](https://pypi.org/project/simple-elmo/))
Dobre jest pytanie jak postały te modele, bo być może chcielibyśmy powtórzyć ten proces uczenia, ale na korpusie wikipedii (chyba nie ma na liście). Ogółem jest tam 6 modułów nauczónych dla języka polskiego.
Wszystkie są bez lematyzacji, co rzeczywiście może być osobnym problemem dla języka polskiego.

***
# Trening 

Repo gdzie opisywne jest trenowanie: [https://github.com/ltgoslo/simple_elmo_training](https://github.com/ltgoslo/simple_elmo_training)
> # Training

> `python3 bilm/train_elmo.py --train_prefix $DATA --size $SIZE --vocab_file $VOCAB --save_dir $OUT`

> where

> `$DATA` is a path to the directory containing 2 or more of (possibly gzipped) plain text files: your training corpus.

> `$SIZE` if the number of word tokens in $DATA (necessary to properly construct and log batches).

> `$VOCAB` is a (possibly gzipped) one-word-per-line vocabulary file to be used for language modeling; it should always contain at least \<S\>, \</S\> and \<UNK\>.

> `$OUT` is a directory where the TensorFlow checkpoints will be saved.


Nie bardzo wiem jak co roprezentruje plik $VOCAB. Tzn jaki powinniśmy stworzyć dla nas.

***

Źródła:

[https://www.analyticsvidhya.com/blog/2019/03/learn-to-use-elmo-to-extract-features-from-text/](https://www.analyticsvidhya.com/blog/2019/03/learn-to-use-elmo-to-extract-features-from-text/)

Inne linki:

[https://towardsdatascience.com/how-to-rank-text-content-by-semantic-similarity-4d2419a84c32](https://towardsdatascience.com/how-to-rank-text-content-by-semantic-similarity-4d2419a84c32)