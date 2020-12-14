
![Elmo](https://cdn.analyticsvidhya.com/wp-content/uploads/2019/03/elmo-2078481_1280-300x200.jpg)

***
# Czym jest ELMo?

Tradycyjne podejście jak word2vec czy GLoVe przypisuje wyrazowi wektor. Czyli każde słowo ma odpowiadający mu wektor.

ELMo uwzględnia kontekst słowa. A więc słowo zawiera wiele wektorów które zależą od kontekstu. Cz←li Elmo jest sposobem repreznetacji semantycznej słowa/zdania.

Zbiór treningoy wygląda następująco:

| id | label | tweet                                                                                                                                                                                                                                                               |
|----|-------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1  | 0     | #fingerprint #Pregnancy Test https://goo.gl/h1MfQV #android #apps #beautiful #cute #health #igers #iphoneonly #iphonesia #iphone                                                                                                                                    |
| 2  | 0     | Finally a transparant silicon case ^^ Thanks to my uncle :) #yay #Sony #Xperia #S #sonyexperias… http://instagram.com/p/YGEt5JC6JM/                                                                                                                                 |
| 3  | 0     | We love this! Would you go? #talk #makememories #unplug #relax #iphone #smartphone #wifi #connect... http://fb.me/6N3LsUpCu                                                                                                                                         |
| 4  | 0     | I'm wired I know I'm George I was made that way                                                                                                                                                                                                                     |
| 5  | 1     | What amazing service! Apple won't even talk to me about a question I have unless I pay them $19.95 for their stupid support!                                                                                                                                        |
| 6  | 1     | iPhone software update fucked up my phone big time Stupid iPhones                                                                                                                                                                                                   |
| 7  | 0     | Happy for us .. #instapic #instadaily #us #sony #xperia #xperiaZ https://instagram.com/p/z9qGfWlvj7/                                                                                                                                                                |
| 8  | 0     | New Type C charger cable #UK http://www.ebay.co.uk/itm/-/112598674021 … #bay #Amazon #etsy New Year #Rob Cross #Toby Young #EVEMUN #McMafia #Taylor #SPECTRE 2018 #NewYear #Starting 2018 #recipes #technology #SamsungGalaxyS9 #iPhoneX pic.twitter.com/PjIwq59WtC |
| 9  | 0     | Bout to go shopping again listening to music #iphone #justme #music #likeforlike #followforfollow… http://instagr.am/p/Vj6bg5tLql/                                                                                                                                  |
| 10 | 0     | Photo: #fun #selfie #pool #water #sony #camera #picoftheday #sun #instagood #boy #cute #outdoor... http://tmblr.co/ZAjC0n1ms_Gp8                                                                                                                                    |
| 11 | 1     | hey #apple when you make a new ipod dont make it a new color or .2inches thinner make it not crash every five fuckin minite.                                                                                                                                        |
| 12 | 1     | Ha! Not heavy machinery but it does what I need it to. @Apple really dropped the ball with that design. #drinkyourhaterade                                                                                                                                          |
| 13 | 1     | Contemplating giving in to the iPhone bandwagon simply because #Cellcom has no new Androids #depressing #IDontWantTo                                                                                                                                                |

W jaki sposób przełożyć to na nasz problem? U nas problem nie jest bianarny.

# Użycie
Możemy zaimportować simple-elmo, z przetronowanymi modelami nauczonymi na różnych korpusach ([https://pypi.org/project/simple-elmo/](https://pypi.org/project/simple-elmo/))
Dobre jest pytanie jak postały te modele, bo być może chcielibyśmy powtórzyć ten proces uczenia, ale na korpusie wikipedii (chyba nie ma na liście). Ogółem jest tam 6 modułów nauczónych dla języka polskiego.
Wszystkie są bez lematyzacji, co rzeczywiście może być osobnym problemem dla języka polskiego.

***
# Trening 

Repo gdzie opisywne jest trenowanie: [https://github.com/ltgoslo/simple_elmo_training](https://github.com/ltgoslo/simple_elmo_training)

***

Źródła:

[https://www.analyticsvidhya.com/blog/2019/03/learn-to-use-elmo-to-extract-features-from-text/](https://www.analyticsvidhya.com/blog/2019/03/learn-to-use-elmo-to-extract-features-from-text/)

Inne linki:

[https://towardsdatascience.com/how-to-rank-text-content-by-semantic-similarity-4d2419a84c32](https://towardsdatascience.com/how-to-rank-text-content-by-semantic-similarity-4d2419a84c32)