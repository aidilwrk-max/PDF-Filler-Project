<!DOCTYPE html>
<html>
<head>
    <title>PDF Generator</title>
    <!-- 1. Load the pdf-lib library from a free network CDN -->
    <script src="https://unpkg.com"></script>
    <style>
        body { font-family: Arial, sans-serif; margin: 30px; line-height: 1.6; }
        .input-group { margin-bottom: 15px; }
        label { display: block; font-weight: bold; }
        input { padding: 8px; width: 250px; }
        button { padding: 10px 15px; background: #007bff; color: white; border: none; cursor: pointer; }
    </style>
</head>
<body>

    <h2>Fill Info to Generate PDF</h2>
    
    <!-- 2. The Form for your data -->
    <div class="input-group">
        <label>Full Name:</label>
        <input type="text" id="userName" placeholder="John Doe">
    </div>
    
    <div class="input-group">
        <label>Date:</label>
        <input type="text" id="currentDate" placeholder="2026-06-24">
    </div>

    <button onclick="generatePDF()">Generate & Download PDF</button>

    <!-- 3. The logic that edits the PDF -->
    <script>
        async function generatePDF() {
            // Get the values typed into the boxes
            const nameValue = document.getElementById('userName').value;
            const dateValue = document.getElementById('currentDate').value;

            if (!nameValue || !dateValue) {
                alert('Please fill out all fields first!');
                return;
            }

            try {
                // Fetch your blank PDF file uploaded in Step 1
                const existingPdfBytes = await fetch('./Direct Bank In (DBI) Forms').then(res => res.arrayBuffer());

                // Load the PDF document into pdf-lib
                const pdfDoc = await PDFLib.PDFDocument.load(existingPdfBytes);
                
                // Get the very first page of the document (0 means 1st page)
                const pages = pdfDoc.getPages();
                const firstPage = pages[0];

                // Draw the text onto the PDF page
                // Note: X is from left to right, Y is from bottom to top
                firstPage.drawText(nameValue, {
                    x: 150, // Adjust this number to align horizontally with your template blank space
                    y: 500, // Adjust this number to align vertically
                    size: 14
                });

                firstPage.drawText(dateValue, {
                    x: 150,
                    y: 450,
                    size: 14
                });

                // Serialize the PDF document to bytes (a binary string)
                const pdfBytes = await pdfDoc.save();

                // Trigger a download automatically in the browser
                const blob = new Blob([pdfBytes], { type: "application/pdf" });
                const link = document.createElement('a');
                link.href = window.URL.createObjectURL(blob);
                link.download = "filled_document.pdf";
                link.click();

            } catch (error) {
                console.error(error);
                alert('Error generating PDF. Make sure "Direct Bank In (DBI) Forms" is uploaded correctly.');
            }
        }
    </script>

</body>
</html>
