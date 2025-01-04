# Context:
Currently we are using JSON file, want to present the data in a NoSQL and vector databases for bettern llm response + RAG model.
1. a NoSQL database to store the raw data we collect from the internet before processing it and pushing it into the vector database. As we work with unstructured text data, the flexibility of the NoSQL database fits.
2. Integrate it with the different job board api's as a unified datawarehouse.
3. FTI design and the LLM Twin architecture

#Decision:
For now the most popular nosql db is mongodb and it has pretty good support for python (https://github.com/mongodb/mongo-python-driver). 
TBD
#Alternatives Considered
TBD
#Reference
tbd

