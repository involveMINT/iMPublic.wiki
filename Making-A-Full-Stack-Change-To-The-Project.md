# Making A Full-Stack Change To The Project #

Our objective for this guide is to add a small feature to the project which will require changes to both the Frontend and Backend to successfully work. We will use a toy example of a "song" (however, feel free to try adding your own concept).

## Making A Backend Change ##

To start, we first have to perform a modification to the Backend to add the concept of a "song" to the project and have it persist in the system. This requires edits to the libs/shared folder and libs/server folders and you will need to how to use typeorm, @orcha, and nestjs.

### Setup Song Data Models ###

1. In the libs/shared/domain/src/lib/domain directory, `mkdir song && cd song` to create the directory which houses our song model files

2. In the song directory create a Song interface (defines what a Song will look like)

![218326030-352f9250-25ca-4ff5-aef5-f8dc4b134056](https://user-images.githubusercontent.com/59340807/219965328-8c774363-9982-487c-9f29-49ef9d6c55dc.png)

3. In the song directory create Song DTO models. These define what the parameters are for Song Backend operations, you should have one for each of the operations you expect would be performed on the Song model.

![218326132-9845d010-4220-4720-a0ab-b008a702d703](https://user-images.githubusercontent.com/59340807/219965352-e0fe5305-2cb9-4d32-9287-9191b522130e.png)

4. In the song directory create a Song query to define what data will be fetched during Song Backend operations

![218326175-18e13ab1-c86c-4b0e-94d0-10e16546f25f](https://user-images.githubusercontent.com/59340807/219965432-9c70793a-d6f4-4362-9b60-f6a1cf7b2fda.png)

5. In the song directory create a SongOrchestration interface (defines the operations that Backend/Frontend can use and their associated input & outputs)

![218326234-d2117e55-6cd5-4963-9835-a26c684a4155](https://user-images.githubusercontent.com/59340807/219965489-8b850215-ca15-4329-b3cf-68db0b43cca7.png)

6. In the song directory create an index.js to export created files and register the song with the parent directory libs/shared/domain/src/lib/domain

![image](https://user-images.githubusercontent.com/59340807/219965590-475711c5-9817-4be4-921e-690ce4093d95.png)

![image](https://user-images.githubusercontent.com/59340807/219965702-7df69115-faf5-4fa7-933e-7b72bfdb8172.png)

### Register Song With Backend ###

1. In the libs/server/core/domain-services/src/lib/ directory, `mkdir song && cd song` to create the directory which houses our Song backend files

2. In the song directory create a SongEntity. This is used to map the Song data model to the Backend database for storing purposes.

![218326348-a3360a6d-4340-47fc-ac6e-7b2d4cd6c740](https://user-images.githubusercontent.com/59340807/219965962-b389fe09-fa36-49fd-a340-9e937a8d699b.png)

3. In the song directory use the SongEntity to create a SongRepository. This is the database table where the Song objects will be stored.

![218326373-9bca1c4e-c210-4e95-a5dc-d8e4dd4938eb](https://user-images.githubusercontent.com/59340807/219966001-2f162d06-26c0-4b2d-becf-da01de1a0b39.png)

4. In the parent directory (libs/server/core/domain-services/src/lib/) register SongEntity and Repository with "server-core-domain-services-module.ts"

![image](https://user-images.githubusercontent.com/59340807/219966096-3983bfd5-d598-4d21-a352-3b612fbabf27.png)

### Implement Server Orchestration ###

1. In the libs/server/core/application-services/src/lib, `mkdir song && cd song` to create the directory which houses the Backend Song business logic.

2. In the Song directory create a SongService to handle the logic for Song backend operations

![image](https://user-images.githubusercontent.com/59340807/219966224-b3e7ff52-3d4f-4926-a91c-287b221a6dcc.png)

3. In the parent directory (libs/server/core/application-services/src/lib) register the SongService with "server-core-application-services.module.ts"

![image](https://user-images.githubusercontent.com/59340807/219966283-02915cf2-ae6f-4697-8cbd-ea6602a40146.png)

4. In the libs/server/orcha/src/lib, `mkdir song && cd song` to create the directory which houses the Backend implementation of Song Orchestration

5. In the Song directory, implement SongOrchestration using the required Backend application services

![image](https://user-images.githubusercontent.com/59340807/219966346-c5e59d10-717d-4826-b671-e237bd6ed510.png)

6. In the parent directory (libs/server/orcha/src/lib) register with "server-orcha.module.ts"

![image](https://user-images.githubusercontent.com/59340807/219966387-bec8c591-456a-470f-9903-ec0b663440ab.png)

### Testing Changes ###

1. Run `npx ng s api` after starting PostgreSQL service

2. Validate that project registers the SongOrchestration

![218326538-749e8140-0839-4b5f-ae64-bee5dfb4feb6](https://user-images.githubusercontent.com/59340807/219966450-b95f92ff-a1ec-4f15-84da-6e220ffbc2b7.png)

3. Use PGAdmin or PSQL to validate that a PostgreSQL table has been generated with appropriate fields

![218326603-3bb2d30f-d938-4140-b80e-836c90359cb1](https://user-images.githubusercontent.com/59340807/219966484-03db5493-3f4c-4bc7-a0d4-54c8763e2abe.png)

If the changes have been validated, then you are ready to move onto the Frontend to allow users to interact with these Backend changes.

## Making A Frontend Change ##

The code for this example can be found on the [onboarding/song-example branch](https://github.com/involveMINT/iMPublic/tree/onboarding/song-example)