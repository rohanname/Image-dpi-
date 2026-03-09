# Image-dpi-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Image Size, DPI & Pixel Format Reducer</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
            color: #333;
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            overflow: hidden;
        }
        
        header {
            background: linear-gradient(to right, #4a00e0, #8e2de2);
            color: white;
            padding: 25px;
            text-align: center;
        }
        
        h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
        }
        
        .subtitle {
            font-size: 1.2rem;
            opacity: 0.9;
        }
        
        .content {
            display: flex;
            flex-wrap: wrap;
            padding: 20px;
        }
        
        .upload-section, .preview-section {
            flex: 1;
            min-width: 300px;
            padding: 20px;
        }
        
        .controls-section {
            flex: 100%;
            padding: 20px;
            border-top: 1px solid #eee;
        }
        
        .upload-area {
            border: 3px dashed #8e2de2;
            border-radius: 10px;
            padding: 40px 20px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
            background-color: #f9f7ff;
        }
        
        .upload-area:hover {
            background-color: #f0ebff;
            transform: translateY(-5px);
        }
        
        .upload-icon {
            font-size: 60px;
            color: #8e2de2;
            margin-bottom: 15px;
        }
        
        .preview-container {
            border: 2px solid #ddd;
            border-radius: 10px;
            padding: 15px;
            background-color: #f9f9f9;
            min-height: 300px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }
        
        .image-preview {
            max-width: 100%;
            max-height: 250px;
            display: none;
        }
        
        .preview-placeholder {
            color: #888;
            text-align: center;
        }
        
        .control-group {
            margin-bottom: 20px;
            padding: 15px;
            background-color: #f8f6ff;
            border-radius: 10px;
        }
        
        .control-label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #4a00e0;
        }
        
        .slider-container {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .slider {
            flex: 1;
            height: 8px;
            -webkit-appearance: none;
            background: #ddd;
            border-radius: 5px;
            outline: none;
        }
        
        .slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: #8e2de2;
            cursor: pointer;
        }
        
        .slider-value {
            min-width: 50px;
            text-align: center;
            font-weight: bold;
            color: #4a00e0;
        }
        
        .pixel-controls {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }
        
        .pixel-input-group {
            flex: 1;
            min-width: 150px;
        }
        
        .pixel-input-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: 500;
        }
        
        .pixel-input {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 5px;
            font-size: 16px;
        }
        
        .aspect-ratio {
            display: flex;
            align-items: center;
            margin-top: 10px;
            gap: 8px;
        }
        
        .format-options {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }
        
        .format-option {
            flex: 1;
            min-width: 120px;
        }
        
        .format-option label {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 10px 15px;
            background-color: #f0ebff;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .format-option input:checked + label {
            background-color: #8e2de2;
            color: white;
        }
        
        .button-group {
            display: flex;
            gap: 15px;
            margin-top: 30px;
            flex-wrap: wrap;
        }
        
        button {
            padding: 12px 25px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            flex: 1;
            min-width: 150px;
        }
        
        .process-btn {
            background: linear-gradient(to right, #4a00e0, #8e2de2);
            color: white;
        }
        
        .process-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(142, 45, 226, 0.4);
        }
        
        .download-btn {
            background: linear-gradient(to right, #00b09b, #96c93d);
            color: white;
        }
        
        .download-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 176, 155, 0.4);
        }
        
        .reset-btn {
            background: linear-gradient(to right, #ff416c, #ff4b2b);
            color: white;
        }
        
        .reset-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(255, 65, 108, 0.4);
        }
        
        .image-info {
            margin-top: 15px;
            padding: 10px;
            background-color: #f0f8ff;
            border-radius: 8px;
            font-size: 14px;
        }
        
        footer {
            text-align: center;
            padding: 20px;
            color: white;
            margin-top: 20px;
        }
        
        @media (max-width: 768px) {
            .content {
                flex-direction: column;
            }
            
            .upload-section, .preview-section {
                width: 100%;
            }
            
            .pixel-controls {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Image Size, DPI & Pixel Format Reducer</h1>
            <p class="subtitle">Reduce image size, adjust DPI, change pixel dimensions and format</p>
        </header>
        
        <div class="content">
            <div class="upload-section">
                <div class="upload-area" id="uploadArea">
                    <div class="upload-icon">📁</div>
                    <h3>Click to Upload Image</h3>
                    <p>or drag and drop your image here</p>
                    <input type="file" id="fileInput" accept="image/*" style="display: none;">
                </div>
                
                <div class="image-info" id="originalInfo">
                    Original image info will appear here
                </div>
            </div>
            
            <div class="preview-section">
                <div class="preview-container">
                    <img id="imagePreview" class="image-preview" alt="Preview">
                    <div class="preview-placeholder" id="previewPlaceholder">
                        Processed image preview will appear here
                    </div>
                </div>
                
                <div class="image-info" id="processedInfo">
                    Processed image info will appear here
                </div>
            </div>
            
            <div class="controls-section">
                <div class="control-group">
                    <label class="control-label">Image Quality</label>
                    <div class="slider-container">
                        <input type="range" min="10" max="100" value="80" class="slider" id="qualitySlider">
                        <span class="slider-value" id="qualityValue">80%</span>
                    </div>
                </div>
                
                <div class="control-group">
                    <label class="control-label">Image Dimensions (Percentage)</label>
                    <div class="slider-container">
                        <input type="range" min="10" max="100" value="100" class="slider" id="sizeSlider">
                        <span class="slider-value" id="sizeValue">100%</span>
                    </div>
                </div>
                
                <div class="control-group">
                    <label class="control-label">Pixel Dimensions (Exact)</label>
                    <div class="pixel-controls">
                        <div class="pixel-input-group">
                            <label for="widthInput">Width (px)</label>
                            <input type="number" id="widthInput" class="pixel-input" min="1" placeholder="Width">
                        </div>
                        <div class="pixel-input-group">
                            <label for="heightInput">Height (px)</label>
                            <input type="number" id="heightInput" class="pixel-input" min="1" placeholder="Height">
                        </div>
                    </div>
                    <div class="aspect-ratio">
                        <input type="checkbox" id="lockAspectRatio" checked>
                        <label for="lockAspectRatio">Maintain aspect ratio</label>
                    </div>
                </div>
                
                <div class="control-group">
                    <label class="control-label">DPI (Dots Per Inch)</label>
                    <div class="slider-container">
                        <input type="range" min="72" max="300" value="96" class="slider" id="dpiSlider">
                        <span class="slider-value" id="dpiValue">96 DPI</span>
                    </div>
                </div>
                
                <div class="control-group">
                    <label class="control-label">Output Format</label>
                    <div class="format-options">
                        <div class="format-option">
                            <input type="radio" id="formatJpg" name="format" value="jpg" checked>
                            <label for="formatJpg">JPEG</label>
                        </div>
                        <div class="format-option">
                            <input type="radio" id="formatPng" name="format" value="png">
                            <label for="formatPng">PNG</label>
                        </div>
                        <div class="format-option">
                            <input type="radio" id="formatWebp" name="format" value="webp">
                            <label for="formatWebp">WebP</label>
                        </div>
                    </div>
                </div>
                
                <div class="button-group">
                    <button class="process-btn" id="processBtn">Process Image</button>
                    <button class="download-btn" id="downloadBtn" disabled>Download Image</button>
                    <button class="reset-btn" id="resetBtn">Reset</button>
                </div>
            </div>
        </div>
    </div>
    
    <footer>
        <p>Image Size, DPI & Pixel Format Reducer Tool &copy; 2023</p>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const fileInput = document.getElementById('fileInput');
            const uploadArea = document.getElementById('uploadArea');
            const imagePreview = document.getElementById('imagePreview');
            const previewPlaceholder = document.getElementById('previewPlaceholder');
            const qualitySlider = document.getElementById('qualitySlider');
            const qualityValue = document.getElementById('qualityValue');
            const sizeSlider = document.getElementById('sizeSlider');
            const sizeValue = document.getElementById('sizeValue');
            const widthInput = document.getElementById('widthInput');
            const heightInput = document.getElementById('heightInput');
            const lockAspectRatio = document.getElementById('lockAspectRatio');
            const dpiSlider = document.getElementById('dpiSlider');
            const dpiValue = document.getElementById('dpiValue');
            const processBtn = document.getElementById('processBtn');
            const downloadBtn = document.getElementById('downloadBtn');
            const resetBtn = document.getElementById('resetBtn');
            const originalInfo = document.getElementById('originalInfo');
            const processedInfo = document.getElementById('processedInfo');
            
            let originalImage = null;
            let processedImageBlob = null;
            let originalWidth = 0;
            let originalHeight = 0;
            let aspectRatio = 1;
            
            // Upload area click event
            uploadArea.addEventListener('click', () => {
                fileInput.click();
            });
            
            // File input change event
            fileInput.addEventListener('change', handleFileSelect);
            
            // Drag and drop functionality
            uploadArea.addEventListener('dragover', (e) => {
                e.preventDefault();
                uploadArea.style.backgroundColor = '#e8e0ff';
            });
            
            uploadArea.addEventListener('dragleave', () => {
                uploadArea.style.backgroundColor = '#f9f7ff';
            });
            
            uploadArea.addEventListener('drop', (e) => {
                e.preventDefault();
                uploadArea.style.backgroundColor = '#f9f7ff';
                
                if (e.dataTransfer.files.length) {
                    fileInput.files = e.dataTransfer.files;
                    handleFileSelect();
                }
            });
            
            // Slider value updates
            qualitySlider.addEventListener('input', () => {
                qualityValue.textContent = qualitySlider.value + '%';
            });
            
            sizeSlider.addEventListener('input', () => {
                sizeValue.textContent = sizeSlider.value + '%';
                updatePixelDimensionsFromPercentage();
            });
            
            dpiSlider.addEventListener('input', () => {
                dpiValue.textContent = dpiSlider.value + ' DPI';
            });
            
            // Pixel dimension inputs
            widthInput.addEventListener('input', () => {
                if (lockAspectRatio.checked && originalWidth > 0) {
                    const newWidth = parseInt(widthInput.value) || 1;
                    const newHeight = Math.round(newWidth / aspectRatio);
                    heightInput.value = newHeight;
                }
                updatePercentageFromPixelDimensions();
            });
            
            heightInput.addEventListener('input', () => {
                if (lockAspectRatio.checked && originalHeight > 0) {
                    const newHeight = parseInt(heightInput.value) || 1;
                    const newWidth = Math.round(newHeight * aspectRatio);
                    widthInput.value = newWidth;
                }
                updatePercentageFromPixelDimensions();
            });
            
            // Process button click
            processBtn.addEventListener('click', processImage);
            
            // Download button click
            downloadBtn.addEventListener('click', downloadImage);
            
            // Reset button click
            resetBtn.addEventListener('click', resetAll);
            
            function handleFileSelect() {
                if (fileInput.files && fileInput.files[0]) {
                    const file = fileInput.files[0];
                    const reader = new FileReader();
                    
                    reader.onload = function(e) {
                        originalImage = new Image();
                        originalImage.onload = function() {
                            // Store original dimensions
                            originalWidth = originalImage.width;
                            originalHeight = originalImage.height;
                            aspectRatio = originalWidth / originalHeight;
                            
                            // Set initial pixel values
                            widthInput.value = originalWidth;
                            heightInput.value = originalHeight;
                            
                            // Display original image info
                            originalInfo.innerHTML = `
                                <strong>Original Image Info:</strong><br>
                                Name: ${file.name}<br>
                                Size: ${(file.size / 1024).toFixed(2)} KB<br>
                                Dimensions: ${originalWidth} × ${originalHeight} px<br>
                                Type: ${file.type}
                            `;
                            
                            // Show original image in preview
                            imagePreview.src = e.target.result;
                            imagePreview.style.display = 'block';
                            previewPlaceholder.style.display = 'none';
                            
                            // Enable process button
                            processBtn.disabled = false;
                        };
                        originalImage.src = e.target.result;
                    };
                    
                    reader.readAsDataURL(file);
                }
            }
            
            function updatePixelDimensionsFromPercentage() {
                if (originalWidth > 0 && originalHeight > 0) {
                    const percentage = sizeSlider.value / 100;
                    const newWidth = Math.round(originalWidth * percentage);
                    const newHeight = Math.round(originalHeight * percentage);
                    
                    widthInput.value = newWidth;
                    heightInput.value = newHeight;
                }
            }
            
            function updatePercentageFromPixelDimensions() {
                if (originalWidth > 0) {
                    const newWidth = parseInt(widthInput.value) || 1;
                    const percentage = Math.round((newWidth / originalWidth) * 100);
                    sizeSlider.value = percentage;
                    sizeValue.textContent = percentage + '%';
                }
            }
            
            function processImage() {
                if (!originalImage) return;
                
                const canvas = document.createElement('canvas');
                const ctx = canvas.getContext('2d');
                
                // Get target dimensions
                let targetWidth, targetHeight;
                
                // Use pixel dimensions if explicitly set, otherwise use percentage
                const usePixelDimensions = widthInput.value && heightInput.value;
                
                if (usePixelDimensions) {
                    targetWidth = parseInt(widthInput.value) || originalWidth;
                    targetHeight = parseInt(heightInput.value) || originalHeight;
                } else {
                    const scaleFactor = sizeSlider.value / 100;
                    targetWidth = Math.round(originalWidth * scaleFactor);
                    targetHeight = Math.round(originalHeight * scaleFactor);
                }
                
                // Set canvas dimensions
                canvas.width = targetWidth;
                canvas.height = targetHeight;
                
                // Draw image with new dimensions
                ctx.drawImage(originalImage, 0, 0, targetWidth, targetHeight);
                
                // Get selected format
                const format = document.querySelector('input[name="format"]:checked').value;
                let mimeType;
                
                switch(format) {
                    case 'jpg':
                        mimeType = 'image/jpeg';
                        break;
                    case 'png':
                        mimeType = 'image/png';
                        break;
                    case 'webp':
                        mimeType = 'image/webp';
                        break;
                    default:
                        mimeType = 'image/jpeg';
                }
                
                // Convert to blob with specified quality
                const quality = qualitySlider.value / 100;
                
                canvas.toBlob(function(blob) {
                    processedImageBlob = blob;
                    
                    // Create object URL for preview
                    const processedUrl = URL.createObjectURL(blob);
                    imagePreview.src = processedUrl;
                    
                    // Display processed image info
                    processedInfo.innerHTML = `
                        <strong>Processed Image Info:</strong><br>
                        Size: ${(blob.size / 1024).toFixed(2)} KB<br>
                        Dimensions: ${targetWidth} × ${targetHeight} px<br>
                        DPI: ${dpiSlider.value}<br>
                        Format: ${mimeType}<br>
                        Quality: ${qualitySlider.value}%
                    `;
                    
                    // Enable download button
                    downloadBtn.disabled = false;
                    
                }, mimeType, quality);
            }
            
            function downloadImage() {
                if (!processedImageBlob) return;
                
                const format = document.querySelector('input[name="format"]:checked').value;
                const extension = format === 'jpg' ? 'jpeg' : format;
                const a = document.createElement('a');
                a.href = URL.createObjectURL(processedImageBlob);
                a.download = `reduced-image.${extension}`;
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
            }
            
            function resetAll() {
                fileInput.value = '';
                originalImage = null;
                processedImageBlob = null;
                originalWidth = 0;
                originalHeight = 0;
                aspectRatio = 1;
                imagePreview.src = '';
                imagePreview.style.display = 'none';
                previewPlaceholder.style.display = 'block';
                originalInfo.textContent = 'Original image info will appear here';
                processedInfo.textContent = 'Processed image info will appear here';
                qualitySlider.value = 80;
                qualityValue.textContent = '80%';
                sizeSlider.value = 100;
                sizeValue.textContent = '100%';
                widthInput.value = '';
                heightInput.value = '';
                dpiSlider.value = 96;
                dpiValue.textContent = '96 DPI';
                document.getElementById('formatJpg').checked = true;
                lockAspectRatio.checked = true;
                processBtn.disabled = true;
                downloadBtn.disabled = true;
            }
        });
    </script>
</body>
</html>
