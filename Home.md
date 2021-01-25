The idea of this project is to investigate the question if there is a relation between the crypto currencies and the news articles.
In a later iteration also normal stock exchange should be checked. But this is a topic for later cause there are a lot different companies, which all would react on different news. Could be easier to take indices which consists of more companies out of a single branch.


## Brain Storming
### Idea 1
* Creating a net that gets an embedding of the news articles. Possible is only the headline or the first sentences. Out of this there should be learned a embedded representation very similar to Word2Vec to encounter some context. Because we need to know the semantics. Could also be possible to try Doc2Vec. But I think that needs even more training data.
* Also we need the context of the crypto currency cause the markets will react to to the same news different in different states. Could be possible to feed multiple currencies to get an better context of the market. This is possible with an RNN and GU or a TDNN with some reasonable horizon.
### Idea 2
* Should also be possible to take tweets from Twitter as an information. Maybe taking a little set of relevant hashtags and find a representation for the tweets. A task would be to evaluate the count of same tweets not to trust on single opinions.


## API
This is an news article api from the new York times maybe helpful in this project
https://developer.nytimes.com/apis