## “Causality for investigational drugs” in Adverse Event

![cas](uploads/images/vahub/qa/cas.jpg)

If you need add values ‘Definitely Related’ and ‘Unlikely Related/Not Related’ to the list of terms of “Causality for investigational drugs” in Adverse Event  please do following steps:

1) First of all you need to upload [causality_decode.csv](uploads/images/vahub/qa/causality_decode.csv) csv file to Azure storage. File content is following:
![cas1](uploads/images/vahub/qa/cas1.png)

File content can be changed.

2) In AdminUI open for editing desired dataset and switch to ‘Create mappings to the source data’ screen:
![cas2](uploads/images/how-to/add-new-adverse-event-item.png)

3) Click ‘Add’ button and select option ‘SAS value decoding information’
![cas3](uploads/images/how-to/add-new-adverse-event-item-2.png)

4) Specify path to decoding file which you previously upload and press Ok:
![cas4](uploads/images/how-to/add-new-adverse-event-item-3.png)

5) Fields for SAS decoding mapping:
![cas5](uploads/images/vahub/qa/cas5.jpg)

6) Select Adverse Event mapping and for field  Causality for investigational drugs in column Decoding Information specify name for decoding column (in attached file it is AECAUS ):
![cas6](uploads/images/vahub/qa/cas6.jpg)

7) Save changes and run ETL .

To use these values decoding mapping should be added to each dataset where you have these values.