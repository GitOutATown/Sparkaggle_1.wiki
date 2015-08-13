Here were going to try to explain what the Spark and Python code is doing exactly, and why.

This may start a little out-of-order, but feel free to do some house-cleaning and better organize the contents ye WikiMeistros!

Richard's question:

Who can explain how the feature dictionary for creating SparseVectors for OHE works. In other words, how do you create the dictionary, query it, what do you get back, and how do you use it? What is it for? Each dictionary entry has two numbers, one that's part of the key, and the other that is the value. What are those numbers? What purpose do they each serve? And why in (3e) do the features need to be sorted? Why do we not just use regular vectors anyway. How many features are there? What's going on here?

Habib's answer:

every possible feature entry is represented within the dictionary - with either a 1 or 0 to represent that feature's status (whether we observe that particular feature) for each observation in the data. a dictionary of length K implies K different feature types in our data, and to query the dictionary we should be able to simply use OHEDict[feature] to return the feature's index value.

the OHEDict allows us to represent these features in a sparse format, by assigning each feature an ID key.

the sparseVector representation summarises the features of each observation with as little storage as required, by only focusing on the features contained by that observation (based on their index position in the OHEDict).

each dictionary entry (or feature type) is a tuple of (key,value) - the key representing the variable that the value is associated with. e.g.. if the 30th variable in our data was height, and for one of the observations we saw height = 180cm the entry in the OHEDict for that feature type (30, 180)

essentially, we've stored lots and lots of features with less space - which probably means the operations can be performed much quicker. 

one thing i'm unsure on is why the features need to be sorted. i assume this was to help with processing, and to help with finding the relevant entries (faster if they are ordered and we know which direction to look) - but interested to know whether there are any other reasons?