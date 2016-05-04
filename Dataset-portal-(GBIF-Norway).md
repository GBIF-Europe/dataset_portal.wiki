## Dataset portal for Darwin Core Archives
GBIF Norway is developing a dataset portal for Darwin Core Archives (event and occurrence core). The idea for the dataset portal is for each dataset to display information provided from within the dataset, but also additional information from the resolver. We also plan to include information provided as annotations connected to the thing using the globally unique identifier (UUID). This could e.g. be information from AnnoSys provided by users at the GBIF portal. For events the dataset portal will show the list of occurrences described from within the dataset. And we will also show a list of measurements and facts, or resource relationships connected to the event.

## Resolver for identifiers (GBIF Norway)
GBIF Norway will collect information for things such as events and occurrences from across different datasets. GBIF Norway offer a resolver for eventIDs and occurrenceIDs provided by Norwegian data publishers using globally unique identifiers (UUIDs). The resolver will collect information about the same dwc:Event or dwc:Occurrence from across any of the Norwegian datasets. The idea is to have the resolver automatically crawl all new Norwegian datasets and updates when they are republished. The resolver will not have any search functions, only lookup by identifier. Yes, this mandates stable identifiers - for the beginning we plan to only include events and occurrences with UUID-identifiers, but could eventually expand to recognize DOIs, etc. The development of the resolver is still in development and does not yet cover all the Norwegian datasets. Our ultimate goal is to simply redirect the resolver to the global GBIF portal when the GBIF portal will offer this same functionality.

## Event-only datasets
We have already published a few datasets including only events (dwc:Event) and no occurrences (dwc:Occurrence). Other datasets with the occurrences reference the events using the eventID. Many of the occurrences from the same events will here be specimens maintained by the university museums in Oslo and in Trondheim. These specimens (at different museums) will have the same eventID UUIDs as declared in the event-only datasets.

### Example:
http://doi.org/10.15468/hwvr0m (280 collecting events)
http://doi.org/10.15468/y6cctp (data publication in progress)
