# Azure Image Processing Using Azure Functions and Node.js

**Automated Image Copying and Compression | Azure Blob Storage | Node.js | Sharp | Serverless Computing**

## 1. Project Overview

This project demonstrates an automated image-processing workflow using Microsoft Azure Functions, Azure Blob Storage, and Node.js.

Whenever a new image is uploaded to the source Blob Storage container, two Azure Blob Trigger functions are activated:

1. **SaveImageFunction:** Copies the original image to a destination storage container.
2. **CompressImageFunction:** Compresses the uploaded image using the Sharp Node.js library and saves the output as a JPEG file.

The project demonstrates how serverless computing can automate file processing without requiring a continuously running virtual machine.

## 2. Project Objectives

- Automatically detect newly uploaded images in Azure Blob Storage.
- Copy original images to another storage account.
- Compress images using the Sharp Node.js library.
- Convert processed images to JPEG format.
- Store copied and compressed images in separate containers.
- Understand event-driven processing using Azure Functions.

## 3. Azure Resources and Configuration

| Resource | Configured Value |
|---|---|
| Resource Group | `rg-image-processing` |
| Function App | `ambersourceimages` |
| Runtime | Node.js |
| Source Storage Account | `amberimagesource26` |
| Destination Storage Account | `amberimagedest26` |
| Source Container | `images` |
| Copy Output Container | `copied-images` |
| Compression Output Container | `compressed-images` |
| Blob Trigger Path | `images/{name}` |

### Storage Configuration

The source storage connection setting was:

```text
amberimagesource26_STORAGE
```

The destination storage connection setting was:

```text
DestinationStorage
```

Connection strings were stored in Azure Function App Application Settings.

**Security Note:** Actual connection-string values and storage credentials are intentionally excluded from this documentation.

## 4. Project Architecture

```text
                  USER
                    |
                    v
             Upload Image
                    |
                    v
        SOURCE STORAGE ACCOUNT
          amberimagesource26
                    |
                    v
             images Container
                    |
           Blob Trigger Event
                    |
          +---------+---------+
          |                   |
          v                   v
  SaveImageFunction    CompressImageFunction
          |                   |
          v                   v
    Copy Original        Process with Sharp
          |               JPEG Quality 60
          v                   |
    copied-images            v
                       compressed-images
          |                   |
          v                   v
     Original Image       Compressed JPEG
```

## 5. Function 1 – SaveImageFunction

### 5.1 Purpose

`SaveImageFunction` is an Azure Blob Trigger function.

It automatically detects new images uploaded to the source container and copies the original image to the destination storage account.

### 5.2 Trigger Configuration

The Blob Trigger configuration was:

```json
{
  "scriptFile": "index.js",
  "bindings": [
    {
      "name": "myBlob",
      "type": "blobTrigger",
      "direction": "in",
      "path": "images/{name}",
      "connection": "amberimagesource26_STORAGE"
    }
  ]
}
```

### 5.3 Processing Workflow

1. A new image is uploaded to the `images` container.
2. The Blob Trigger detects the uploaded image.
3. The function receives the image data.
4. The function connects to the destination storage account using `DestinationStorage`.
5. The `copied-images` container is created if it does not exist.
6. The original image is uploaded to the destination container.

### 5.4 Result

The function was tested by uploading a new image to the source container.

The uploaded image appeared in the destination storage account inside:

```text
amberimagedest26
    |
    └── copied-images
```

**Outcome:** Original image copying was confirmed.

## 6. Function 2 – CompressImageFunction

### 6.1 Purpose

`CompressImageFunction` is another Azure Blob Trigger function connected to the same source container.

It uses the Sharp library to process uploaded images and convert them into JPEG format with quality set to 60.

The compressed image is stored separately in the `compressed-images` container.

### 6.2 Trigger Configuration

```json
{
  "scriptFile": "index.js",
  "bindings": [
    {
      "name": "myBlob",
      "type": "blobTrigger",
      "direction": "in",
      "path": "images/{name}",
      "connection": "amberimagesource26_STORAGE"
    }
  ]
}
```

### 6.3 Required Node.js Packages

The following packages were installed through the Kudu Remote Execution Console in the Function App `wwwroot` directory:

```bash
npm install @azure/storage-blob
npm install sharp
```

**Package Purposes**

| Package | Purpose |
|---|---|
| `@azure/storage-blob` | Connects to Azure Blob Storage and uploads output files. |
| `sharp` | Processes images and performs JPEG compression. |

### 6.4 Compression Implementation

The following Node.js code was used for image compression:

```javascript
const sharp = require("sharp");
const { BlobServiceClient } = require("@azure/storage-blob");

module.exports = async function (context, myBlob) {
    try {
        const connectionString = process.env.DestinationStorage;

        const blobServiceClient =
            BlobServiceClient.fromConnectionString(connectionString);

        const containerClient =
            blobServiceClient.getContainerClient("compressed-images");

        await containerClient.createIfNotExists();

        const originalName =
            context.bindingData.name || "image";

        const compressedBuffer = await sharp(myBlob)
            .jpeg({ quality: 60 })
            .toBuffer();

        const outputName =
            originalName.replace(/\.[^/.]+$/, "") + ".jpg";

        const blockBlobClient =
            containerClient.getBlockBlobClient(outputName);

        await blockBlobClient.uploadData(compressedBuffer, {
            blobHTTPHeaders: {
                blobContentType: "image/jpeg"
            }
        });

        context.log("Image compressed successfully:", outputName);
        context.log("Original size:", myBlob.length, "Bytes");
        context.log("Compressed size:", compressedBuffer.length, "Bytes");

    } catch (error) {
        context.log.error("Compression failed:", error);
        throw error;
    }
};
```

### 6.5 Code Explanation

| Code | Purpose |
|---|---|
| `require("sharp")` | Imports the Sharp library. |
| `BlobServiceClient` | Connects to Azure Blob Storage. |
| `process.env.DestinationStorage` | Reads the destination connection string. |
| `getContainerClient()` | Accesses the destination container. |
| `createIfNotExists()` | Creates the container if required. |
| `sharp(myBlob)` | Loads the uploaded image for processing. |
| `.jpeg({ quality: 60 })` | Encodes the image as JPEG at quality 60. |
| `toBuffer()` | Generates the processed image data. |
| `uploadData()` | Uploads the compressed image. |

### 6.6 Processing Workflow

1. A new image is uploaded to the source `images` container.
2. The Blob Trigger passes the image data to the function.
3. Sharp processes the image.
4. The image is encoded as JPEG with quality set to 60.
5. The output filename is generated with a `.jpg` extension.
6. The compressed image is uploaded to `compressed-images`.
7. The function logs the original and compressed file sizes.

### 6.7 Result

The compressed JPEG output appeared in:

```text
amberimagedest26
    |
    └── compressed-images
```

**Outcome:** Compressed image output was confirmed.

## 7. Application Settings and Runtime Configuration

The following settings were configured in the Azure Function App:

| Setting | Value |
|---|---|
| `FUNCTIONS_WORKER_RUNTIME` | `node` |
| `FUNCTIONS_EXTENSION_VERSION` | `~4` |
| `amberimagesource26_STORAGE` | Source storage connection setting |
| `DestinationStorage` | Destination storage connection setting |

### Why Application Settings?

Application settings allow functions to access configuration values without hardcoding sensitive information inside the source code.

Connection strings were kept in Azure Function App settings rather than being included in the project documentation.

## 8. Testing and Verification

The workflow was tested by uploading a new image to the source storage container.

### Testing Steps

1. Opened the `amberimagesource26` storage account.
2. Opened the `images` container.
3. Uploaded a test image.
4. Verified that the original image appeared in `copied-images`.
5. Verified that the compressed JPEG appeared in `compressed-images`.
6. Checked the function invocation logs.

### Test Results

| Test Case | Expected Output | Observed Result |
|---|---|---|
| Upload image to source | Blob Trigger detects image | Trigger ran |
| SaveImageFunction | Image appears in copied-images | Copy confirmed |
| CompressImageFunction | JPEG appears in compressed-images | Output confirmed |
| Compare file sizes | Compressed file is smaller | Check invocation logs for actual byte counts |

**Important:** The appearance of the compressed output confirms that the compression function generated a JPEG file. To prove the actual size reduction, compare the original and compressed byte counts in the invocation logs.

## 9. Issues and Troubleshooting

### Function App Code Loading Issue

During implementation, the Function App showed an error:

```text
Worker was unable to load entry point 'index.js':
File does not exist.
```

**Reason:**

The Node.js function configuration referenced `index.js`, but the required entry-point file was missing from the Function App root directory.

**Important troubleshooting points:**

- Verify that the root `index.js` exists when `host.json` uses it as the main entry point.
- Check the function folder structure.
- Confirm that `function.json` points to the correct script file.
- Verify that required npm packages are installed.
- Check Application Insights invocation logs.

This issue highlighted the importance of correct Node.js Azure Functions project structure.

## 10. Final Workflow Summary

```text
User Uploads Image
        |
        v
Source Storage Account
amberimagesource26
        |
        v
Source Container: images
        |
        +-------------------------+
        |                         |
        v                         v
SaveImageFunction        CompressImageFunction
        |                         |
        v                         v
Copy Original Image       Sharp Image Processing
        |                         |
        v                         v
copied-images             JPEG Quality 60
                                  |
                                  v
                         compressed-images
```

## 11. Final Project Checklist

- [x] Resource group created.
- [x] Source storage account created.
- [x] Destination storage account created.
- [x] Source `images` container configured.
- [x] Destination `copied-images` container configured.
- [x] Destination `compressed-images` container configured.
- [x] Azure Function App created.
- [x] Node.js runtime configured.
- [x] SaveImageFunction configured.
- [x] CompressImageFunction configured.
- [x] Azure Storage Blob SDK installed.
- [x] Sharp package installed.
- [x] Application settings configured.
- [x] Original image copying tested.
- [x] JPEG compression output tested.
- [x] Function invocation logs checked.

## 12. Suggested Screenshots for Submission

The following screenshots can be added to demonstrate the practical implementation:

1. Azure Resource Group showing project resources.
2. Function App overview showing `ambersourceimages`.
3. SaveImageFunction configuration.
4. Source `images` container showing the uploaded test image.
5. Destination `copied-images` container showing the copied original.
6. CompressImageFunction successful invocation and logs.
7. Destination `compressed-images` container showing the JPEG output.

## 13. Skills Learned

Through this project, I gained practical experience with:

- Azure Functions.
- Azure Blob Storage.
- Blob Trigger configuration.
- Node.js serverless development.
- Azure Storage SDK.
- Sharp image processing.
- JPEG compression.
- Azure Function App settings.
- Kudu Remote Execution Console.
- Application Insights and invocation logs.
- Event-driven cloud architecture.
- Automated image processing workflows.

## 14. Conclusion

This project demonstrates an event-driven image-processing workflow using Azure Functions, Azure Blob Storage, and Node.js.

SaveImageFunction automatically copies uploaded images to a destination container, while CompressImageFunction uses Sharp to generate JPEG-compressed images in a separate container.

The practical work provided hands-on experience with serverless computing, cloud storage integration, Node.js packages, application configuration, and automated image processing on Microsoft Azure.
