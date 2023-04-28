# Common Errors

### 1. Password authentication failed for user `postgres`

<img width="796" alt="Screenshot 2023-04-05 at 11 12 54 PM" src="https://user-images.githubusercontent.com/62992282/231597683-90e926cd-d997-468a-a364-b7e03358ccd9.png">

- Are you using the password you created for user `postgres` in `environment.ts` → `typeOrmConfig` → `password`?
- Note: this is different from the master password you created when opening PgAdmin for the first time. This is also the same password that you supply in the image below

<img width="704" alt="Screenshot 2023-04-05 at 11 19 48 PM" src="https://user-images.githubusercontent.com/62992282/231610509-8fe941b8-97f1-4f4b-8247-c1ef9988e3b5.png">

### 2. Running the server using `npx ng s api` produces many errors

<img width="793" alt="Screenshot 2023-04-05 at 11 26 27 PM" src="https://user-images.githubusercontent.com/62992282/231610595-829b3037-19cb-42b7-bc0a-392c9ad8a7ea.png">

- Did you copy the `environment.ts` file from [iMConfig](https://github.com/involveMINT/iMConfig/blob/main/environment.ts)?

### 3. Error on Admin Login

<img width="340" alt="Screenshot 2023-04-05 at 11 31 24 PM" src="https://user-images.githubusercontent.com/62992282/231610946-12d63bc8-5cb6-47a1-9dd8-679858646272.png">

- Did you replace `environment.ts` → `adminPasswordHash` with the correct value?

### 4. QueryFailedError (e.g. column "flagCount" of relation "Comment" contains null values)

<img width="1010" alt="Screenshot 2023-04-06 at 1 01 28 PM" src="https://user-images.githubusercontent.com/62992282/231612129-34f22024-281c-4b19-b686-bfa01a52f043.png">

- Did you make changes to any `model.ts` file, or pull any changes to `model.ts` files?
- If so, you need to delete old entries in the relevant database tables which contain null values for the new fields added to the model
1. Go to PgAdmin → Servers → Databases → Involvemint → Schemas → Tables → find the relevant table
2. Click “View Data” (Option + Shift + V)
3. Under “Data Output”, select all old entries and delete
4. Refresh the Involvemint database

### 5. Error on Submit Sp Application (when trying to create a ServePartner account to create projects)

<img width="950" alt="Screenshot 2023-04-28 at 12 38 31 PM" src="https://user-images.githubusercontent.com/62992282/235204938-8c80a7d8-29fd-4a54-8d46-0ca86c23fc94.png">

- Follow instructions in [this](https://docs.google.com/document/d/1imtaBc3GKcnwyPHYMIVAdnuDHsuJH4aslbbJRYeMm3I/edit) document under _Creating Activity Posts (for testing)_, step 2

### 6. Error on Process Enrollment Application (when trying to approve ChangeMaker application as ServePartner)

<img width="419" alt="Screenshot 2023-04-06 at 11 56 08 AM" src="https://user-images.githubusercontent.com/62992282/231613568-0122a25d-6bb7-465e-bc54-a0698fa22497.png">

- Did you create a separate account to join the project as a ChangeMaker?
- If you find yourself switching between ChangeMaker and ServePartner within the same account to submit enrollments, you need to create a separate account and join the project from there
