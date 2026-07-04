# AI Purchase Order Parser

## Overview

This project is an AI-powered document processing system that extracts structured information from purchase order PDFs. It combines PDF text extraction with Google's Gemini API to automatically identify and organize purchase order details into structured JSON and Excel formats.

## Features

- Extract text from PDF purchase orders
- AI-powered information extraction using Gemini
- Convert unstructured documents into structured JSON
- Export extracted data to Excel
- REST API built with FastAPI
- Supports automated document processing workflows

## Tech Stack

- Python
- Google Gemini API
- pdfplumber
- FastAPI
- Pandas
- OpenPyXL
- Uvicorn

## Workflow

1. Upload a purchase order PDF.
2. Extract text using pdfplumber.
3. Send extracted text to Gemini for structured parsing.
4. Validate and normalize the extracted fields.
5. Export results as JSON and Excel.
6. Access the functionality through a FastAPI endpoint.

## Future Improvements

- Support multiple document formats.
- Batch document processing.
- OCR support for scanned PDFs.
- Docker deployment.
- Integration with cloud storage.

## Author

**Venaya**
