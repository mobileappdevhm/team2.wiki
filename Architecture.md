# Architecture
_We adhere as strictly as possible to the Architecture guidelines lined out on the master repository._

## Constraints
Seeing as the backend connection isn't finished yet, we resorted to using a mock service, that provides sample data if requested. We realised this concept as a factory, so that we can easily swap out our data source, when the api is finalized.

 _team2/lib/connect/dataprovider/data.dart_  is our implementation of the factory class. This class exposes all methods needed to get sample data.

 _team2/lib/connect/dataprovider/_ in this package you can find our sample implementations of all data providers.

## Data Model
Below is our current implementation of our Data Model. Please keep in mind that it is nowhere near finished and shouldn't be seen as final.
![](https://drive.google.com/file/d/1ZeAfYpK58rwpqTQ2kTBVrQYe1PikGGBR/preview)