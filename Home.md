Welcome to the LearnWebhookTest wiki!
Testing Webhook more changes
DocumentId() in cosmos sql api is getting unique id from rid for existing document.
It will be great if we could get current or next coming value of internal counter which is used for DocumentId().
There should be internal counter when generating rid, so I ask for readonly access on this value to predict what will be DocumentID value for next inserted document.
I want to use this value for doc ID which will be unique and could be determined before actual document insertion.
I don't want to use GUID as ID because it is large and resulting more RU/s consumption, I will be happy to use internal id counter rather than implement my own which will have additional RU/s cost.
Thanks.
