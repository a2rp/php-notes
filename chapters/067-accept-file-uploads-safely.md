# 067 - Accept File Uploads Safely

**Course section:** Dates and reusable application building blocks

**Prerequisites:** Chapter 064 - Work with Files in PHP and Chapter 058 - Validate Form Input on the Server

**Core idea:** A safe upload checks the request error, size, and actual file type, then assigns a server-generated name and stores the file in a controlled directory.

| [Previous: Create and Write PHP Files](066-create-and-write-php-files.md) | [All chapters](../README.md) | [Next: Read and Set Browser Cookies](068-read-and-set-browser-cookies.md) |
| --- | :---: | ---: |

## Build the upload form

The form must use `multipart/form-data`. A normal URL-encoded form does not send file bytes in the expected way.

```html
<form action="upload.php" method="post" enctype="multipart/form-data">
    <label for="document">Choose a PDF document</label>
    <input id="document" name="document" type="file" accept="application/pdf" required>
    <button type="submit">Upload document</button>
</form>
```

The `accept` attribute is a picker hint, not a security check. A client can submit a different file regardless of the visible picker filter.

## Understand the upload entry

PHP places uploaded file details in `$_FILES`. Check `error` before using `tmp_name`. The original filename and browser-provided content type are untrusted.

Common `error` values include `UPLOAD_ERR_OK`, `UPLOAD_ERR_NO_FILE`, `UPLOAD_ERR_INI_SIZE`, and `UPLOAD_ERR_FORM_SIZE`. Handle them before inspecting the temporary file.

## Validate and move one PDF

```php
<?php
$message = "";
$maxBytes = 2 * 1024 * 1024;
$upload = $_FILES["document"] ?? null;

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    if (!is_array($upload) || !isset($upload["error"], $upload["tmp_name"], $upload["size"])) {
        $message = "No valid upload was received.";
    } elseif ($upload["error"] !== UPLOAD_ERR_OK) {
        $message = "The upload did not complete. Check the file and try again.";
    } elseif (!is_uploaded_file($upload["tmp_name"])) {
        $message = "The temporary upload could not be verified.";
    } elseif ($upload["size"] > $maxBytes) {
        $message = "Choose a file no larger than 2 MB.";
    } else {
        $finfo = new finfo(FILEINFO_MIME_TYPE);
        $mimeType = $finfo->file($upload["tmp_name"]);
        $extensions = ["application/pdf" => "pdf"];

        if (!isset($extensions[$mimeType])) {
            $message = "Only PDF documents are accepted.";
        } else {
            $uploadDirectory = __DIR__ . "/private-uploads";
            if (!is_dir($uploadDirectory) && !mkdir($uploadDirectory, 0700, true) && !is_dir($uploadDirectory)) {
                throw new RuntimeException("The upload directory could not be created.");
            }

            $storedName = bin2hex(random_bytes(16)) . "." . $extensions[$mimeType];
            $destination = $uploadDirectory . DIRECTORY_SEPARATOR . $storedName;

            if (move_uploaded_file($upload["tmp_name"], $destination)) {
                $message = "The PDF was uploaded successfully.";
            } else {
                $message = "The file could not be stored.";
            }
        }
    }
}
?>
<p role="status"><?= htmlspecialchars($message, ENT_QUOTES, "UTF-8") ?></p>
```

This example uses Fileinfo to inspect the temporary file and allows only a MIME type mapped by the application. File signatures are a useful check but do not prove a document is harmless. For sensitive systems, also scan uploads, limit page count or dimensions where relevant, and serve files with safe content headers.

## Keep uploaded files away from executable code

- Prefer storage outside the public web root. If files must be web-accessible, configure the server to prevent script execution in that directory.
- Generate a random storage name. Do not trust the client's original filename as a path.
- Keep an authorized mapping between an application record and the stored filename.
- Enforce size limits in both PHP configuration and application code.
- Do not display or execute a file just because its extension looks acceptable.

## Solved review questions

1. **Why is `enctype="multipart/form-data"` needed?** It tells the browser to encode file content for a multipart form submission.
2. **Can `accept="application/pdf"` secure the upload?** No. It only guides the file picker; the server must inspect the received file.
3. **Why generate a new storage name?** It avoids path manipulation, collisions, and trusting a misleading client filename.
4. **Why check the upload error code first?** If PHP did not receive a complete file, its temporary path and metadata should not be treated as a valid upload.

## Solved exercises

1. **Set a 5 MB application limit.** Use `$maxBytes = 5 * 1024 * 1024` and compare against the uploaded byte count.
2. **Allow PNG and JPEG files.** Map the MIME types `image/png` and `image/jpeg` to server-chosen extensions, then use the detected MIME type for the lookup.
3. **Why not name the saved file with `$_FILES["document"]["name"]`?** It is client-controlled and can contain confusing or malicious path characters.

## Solved coding challenge: upload a profile image

Accept only JPEG or PNG images up to 3 MB and create a random name.

```php
<?php
$allowed = ["image/jpeg" => "jpg", "image/png" => "png"];
$file = $_FILES["avatar"] ?? null;
$status = "Choose an image to upload.";

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    if (is_array($file) && ($file["error"] ?? null) === UPLOAD_ERR_OK
        && is_uploaded_file($file["tmp_name"])
        && $file["size"] <= 3 * 1024 * 1024) {
        $mime = (new finfo(FILEINFO_MIME_TYPE))->file($file["tmp_name"]);
        if (isset($allowed[$mime])) {
            $directory = __DIR__ . "/private-avatars";
            if (!is_dir($directory)) {
                mkdir($directory, 0700, true);
            }
            $name = bin2hex(random_bytes(16)) . "." . $allowed[$mime];
            $status = move_uploaded_file($file["tmp_name"], $directory . "/" . $name)
                ? "Image uploaded."
                : "Could not save the image.";
        } else {
            $status = "Only JPEG and PNG images are allowed.";
        }
    } else {
        $status = "The image is missing, too large, or could not be uploaded.";
    }
}
?>
<form method="post" enctype="multipart/form-data">
    <label for="avatar">Profile image</label>
    <input id="avatar" name="avatar" type="file" accept="image/png,image/jpeg" required>
    <button type="submit">Upload</button>
</form>
<p role="status"><?= htmlspecialchars($status, ENT_QUOTES, "UTF-8") ?></p>
```

In production, also check that the storage directory creation succeeded, configure the PHP upload limits, and ensure uploaded images cannot be executed by the web server.

| [Previous: Create and Write PHP Files](066-create-and-write-php-files.md) | [All chapters](../README.md) | [Next: Read and Set Browser Cookies](068-read-and-set-browser-cookies.md) |
| --- | :---: | ---: |

## References

- [Handling file uploads](https://www.php.net/manual/en/features.file-upload.php)
