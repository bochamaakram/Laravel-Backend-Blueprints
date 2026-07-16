# 📁 File Upload Handling

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Strategy

| Aspect | Decision |
|--------|----------|
| Engine | **Laravel Storage Facade** (Filesystem) |
| Disk (dev / o2switch) | Local public disk (`storage/app/public/` symlinked to `public/storage/`) |
| Disk (production CDN) | Cloud Storage S3 / Google Cloud Storage (via `league/flysystem` adapters) |
| Max Size | Controlled in Form Requests via config parameter `UPLOAD_MAX_SIZE_MB` |
| Allowed Mimes | Configured in Form Requests (e.g. `image/jpeg`, `image/png`, `application/pdf`) |

---

## 2. Validation & Storage Implementation

### 2.1 Secure File Validation
Laravel automatically handles secure MIME type validation using PHP's native `fileinfo` extension. Under the hood, this inspects the **magic-bytes** signature of the file buffer rather than trusting the client-sent extension or mime headers. This prevents extension-spoofing attacks (e.g. a PHP backdoor renamed to `image.jpg`).

```php
// app/Http/Requests/UploadFileRequest.php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class UploadFileRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        $maxSizeKb = config('filesystems.max_size_mb', 10) * 1024;
        $allowedMimes = config('filesystems.allowed_types', 'jpeg,png,pdf');

        return [
            'file' => "required|file|mimes:{$allowedMimes}|max:{$maxSizeKb}",
        ];
    }
}
```

### 2.2 Upload Controller
Store files with generated UUIDs and log metadata to the database:

```php
// app/Http/Controllers/FileUploadController.php
namespace App\Http\Controllers;

use App\Http\Requests\UploadFileRequest;
use App\Models\FileEntry;
use Illuminate\Http\JsonResponse;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Str;

class FileUploadController extends Controller
{
    public function store(UploadFileRequest $request): JsonResponse
    {
        $uploadedFile = $request->file('file');
        
        // Generate secure random file name (prevents duplicate key conflicts)
        $uuid = (string) Str::uuid();
        $extension = $uploadedFile->getClientOriginalExtension();
        $fileName = "{$uuid}.{$extension}";

        // Save to public disk (storage/app/public/uploads/)
        $path = $uploadedFile->storeAs('uploads', $fileName, 'public');

        // Capture database metadata
        $fileEntry = FileEntry::create([
            'filename' => $fileName,
            'original_name' => $uploadedFile->getClientOriginalName(),
            'mime_type' => $uploadedFile->getMimeType(), // Auto-resolved via magic-bytes
            'size' => $uploadedFile->getSize(), // In bytes
            'path' => Storage::disk('public')->url($path),
            'uploaded_by_id' => $request->user()->id,
        ]);

        return $this->created($fileEntry);
    }
}
```

---

## 3. Database Metadata Model

```php
// app/Models/FileEntry.php
namespace App\Models;

use Illuminate\Database\Eloquent\Concerns\HasUuids;
use Illuminate\Database\Eloquent\Model;

class FileEntry extends Model
{
    use HasUuids;

    protected $table = 'files';

    protected $fillable = [
        'filename',
        'original_name',
        'mime_type',
        'size',
        'path',
        'uploaded_by_id',
    ];
}
```

---

## 4. Rules

1. **Never** preserve the original user-supplied file name during disk writes. Always generate a unique string using `Str::uuid()`.
2. **Never** trust the MIME type or file extension declared by the client HTTP request header. Rely strictly on Laravel's `mimes` validator which implements native magic-bytes inspection.
3. **Always** block PHP execution inside the uploads folder. On **o2switch**, ensure an `.htaccess` file is placed inside the uploads directory (`/public/storage/uploads/.htaccess`) to disable script execution:
   ```apache
   # Prevent execution of any scripts in the uploads directory
   <FilesMatch "\.(php|php3|php4|php5|phtml|pl|py|jsp|asp|sh|cgi)$">
       ForceType text/plain
       Deny from all
   </FilesMatch>
   ```
4. Save file path records in the database to manage cleanups and orphans checking.
5. In production, serve assets using CDN URLs or static Apache virtual folders rather than calling PHP streams.
