1. **In the DREQ paper, how do you handle the potential issue of combining entity-centric weights and document-centric weights when stacking entity vectors and text vectors? Specifically, how do you ensure that the entity part of the model is informed by the document representation, given that they might be added together with some interpolation weight?**

> In the DREQ model, the potential issue of combining entity-centric and document-centric weights is addressed through a linear projection that effectively integrates these components. Here’s a detailed breakdown:
> 
> 1. **Document Embeddings**: There are two types of document embeddings:
>    - **Text Embedding**: This captures the textual information of the document.
>    - **Entity-Centric Embedding**: This is a weighted sum of all entity embeddings in the document, where the weights are the rank scores of the entities.
> 
> 2. **Interaction Learning**: The model learns how the query and document embedding components interact with each other through explicit operations:
>    - **Sum, Difference, and Multiplication Vectors**: These operations explicitly capture interactions between the query and document embeddings.
> 
> 3. **Linear Projection**: Both the text and entity-centric embeddings are combined using a linear projection. This projection can be seen as a weighted sum where the weights are learned during training. It ensures that the entity part and the text part are not treated independently but are integrated in a way that the overall model can learn their combined importance.
> 
> 4. **Interpolation**: The final integration involves an interpolation weight that combines the trained entity part and the trained document part. This interpolation ensures that the entity-centric and document-centric information are cohesively combined, allowing the entity part of the model to be informed by the document representation.
> 
> In essence, while the entity and document embeddings are initially trained separately, their combination through learned weights and interactions ensures that the final representation is an informed and integrated one, addressing the concern of their independence in scoring.

2. **How did you fine-tune the entity embedding from the BERT `[CLS]` token?**

> We fine-tuned a BERT model using an entity ground truth derived from the document ground truth through the following steps:
> 
> 1. **Deriving Entity Ground Truth**: All entities within all relevant documents were defined as relevant. The relevance labels from the > documents were transferred to the entities. For example, if a document had a relevance label of 2, all entities within that document were > also assigned a relevance label of 2 in the entity ground truth.
> 
>2. **Model and Training Setup**: We used the [`bert-base-uncased`](https://huggingface.co/google-bert/bert-base-uncased) model from Hugging Face for this fine-tuning process. The fine-tuning was conducted using PyTorch's [`CrossEntropyLoss`](https://pytorch.org/docs/stable/generated/torch.nn.CrossEntropyLoss.html) function.


3. **What does it mean to "transfer the relevance labels from documents to entities in the document based on the assumption that a relevant document contains relevant entities"? Is this for the candidate set? If used for training, how do you apply it during testing? By "transfer," do you mean using the entities linked in the document as ground truth relevant entities? If so, wouldn't that conflict with the claim that not all entities mentioned are equally relevant?**

> To clarify:
> 
> 1. **Transferring Relevance Labels**: By "transfer the relevance labels from documents to entities," we mean that we assume all entities within a relevant document are also relevant. For example, if a document has a relevance label of 2, all entities within that document are assigned a relevance label of 2. This assumption is used to create an entity ground truth from the document ground truth.
> 
> 2. **Candidate Set**: Yes, this approach is used to create a candidate set of relevant entities for training. It helps in defining which entities within the documents are considered relevant based on the relevance of the document itself.
> 
> 3. **Training vs. Testing**:
>    - **Training**: During training, we use this entity ground truth to fine-tune the model. The model learns to rank entities based on their relevance as inferred from the document labels.
>    - **Testing**: At test time, the model predicts a rank score for entities given a document. It applies the learned ranking mechanism to evaluate and rank entities within new documents. The testing phase does not directly transfer document labels to entities; instead, it relies on the learned representations and relevance scores from training to make predictions about entity relevance.
> 
> 4. **Using Linked Entities as Ground Truth**: Yes, by "transfer," we mean using the entities linked in the document as ground truth relevant entities.
> 
> 5. **Addressing the Conflict**: Initially, we assume that all entities in a relevant document are equally relevant to simplify the creation of the training dataset. However, we recognize that not all entities mentioned in a document are equally relevant.
> 
>    To identify the most important entities, we train a separate entity ranking model. This model predicts a rank score for entities in a pool created by combining all entities from all candidate documents. The ranking tells us which entities are more important for understanding the query. For example, an entity ranked 1 might come from a document ranked 50, and an entity ranked 2 might come from a document ranked 20. This suggests that the document ranked 50 contains a very important entity for the query and might need to be ranked higher.

4. **You write "Query-specific Entity Centric Document Embedding." But these are just Wikipedia descriptions embedded, right?**

> The "Query-specific Entity Centric Document Embedding" goes beyond just embedding Wikipedia descriptions. We start by representing each entity in a document using embeddings from Wikipedia2Vec, which capture the relationships and contexts between entities. Then, we create a document representation that is specific to the query by combining these entity embeddings. 
> 
> The key is that we weigh each entity embedding based on its relevance to the query. These weights are determined by how well each entity matches the query, ensuring that entities more relevant to the query are given higher importance in the final document representation.
> 
> So, while the embeddings originate from Wikipedia2Vec, the final representation is tailored to the query.

5. **Does DREQ work because the candidate generating baseline BM25+RM3 provides decent results?**

> Yes, DREQ works effectively because the candidate generation step using baseline methods like BM25+RM3 provides a strong foundation, achieving a decent Mean Average Precision (MAP) and Recall (for exact numbers, see paper). Having a high-recall candidate set is crucial because if there are no relevant documents in the candidate set to begin with, DREQ cannot do much. DREQ is essentially a high-precision method that improves precision at the top ranks by refining and re-ranking the candidates using query-specific entity-centric embeddings to enhance relevance and accuracy.


6. **We are looking at Fig 2a and trying to understand the results for the most difficult bracket of queries. You have essentially not a single relevant document in the top 20, yet you are identifying entities from these documents that lead you to the right documents. What is happening here?**
 
> There are relevant documents beyond the top 20, and we are getting entities from those documents. For example, if a candidate document at rank 50 contains an entity that has been ranked 1 by the entity ranking model, DREQ will try to push this document up the ranking. This means that even though the initial top 20 documents might not contain relevant documents, the entities identified from documents ranked lower can help in identifying and promoting the truly relevant documents higher in the ranking.
