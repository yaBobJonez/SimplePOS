# SimplePOS

A simple, multi-component Point-of-Sale (POS) simulation software built with C++17 and Qt 6 (Qt Quick / QML).
It consists of a main POS checkout application backed by a local TCP server and SQLite storage, as well as two companion apps that simulate a barcode scanner and a card payment terminal.
Note that the app is only an experiment and is not intended for real-world use; it has a limited set of features and does not integrate with real payment systems.

[![SimplePOS Demonstration](https://img.youtube.com/vi/B_-Teym8XWY/maxresdefault.jpg)](http://www.youtube.com/watch?v=B_-Teym8XWY)

## Features

- **Checkout interface:** searchable item grid, manual entry by item ID, live cart table with right-click removal, and subtotal/tax/total calculations.
- **Item catalog:** local SQLite database (using `QtQuick.LocalStorage`) for managing items, dialogs for persisted merchant and taxation info (legal entity, address, taxpayer ID, VAT percentage).
- **Cash & card payments:** cash checkout calculates change and completes immediately; card checkout sends a payment request to the connected terminal and waits for approval or cancellation.
- **Receipt printing:** prints via the system print dialog when printers are available; otherwise receipts are exported as 57.5 mm-wide PDFs and previewed directly in the app (`PdfMultiPageView`).
- **Scanner simulator:** a barcode scanner that sends input item ID and quantity over TCP.
- **Terminal simulator:** a contactless card terminal with a drag-and-drop card animation and randomized approval details.

## Repository Structure

```text
SimplePOS/
├── CMakeLists.txt          # Top-level CMake configuration
├── main.cpp                # Application entry point; wires CartItemModel and Server to QML
├── include/                # C++ headers (CartItem, CartItemModel, ReceiptPrinter, Server)
├── src/                    # C++ implementations
├── ui/                     # QML views (Checkout, CheckoutSummary, ItemsDatabase, dialogs)
├── Scanner/                # Standalone barcode scanner simulator (app_Scanner)
├── Terminal/               # Standalone card terminal simulator (app_Terminal)
└── legal/                  # License, copyright, and third-party notices
```

## Building and Running

Requires CMake 3.19 or newer; a C++17-compatible compiler; Qt 6.5+ with Qml, Quick, and PrintSupport modules (see legal/INSTALL.txt for installation instructions).

```bash
mkdir build && cd build
cmake ..
cmake --build .
```

This builds three executables inside `build/`: SimplePOS (starts a TCP server on port 43000), app_Scanner, and app_Terminal.
Launch SimplePOS first, then start app_Scanner and/or app_Terminal and click Connect in each companion window to pair them with the POS over localhost:43000.

## License & Legal Notices

Licensed under the _Academic Free License v3.0 (AFL-3.0)_ (legal/AFL-3.0.txt). See files under `legal/` for more information.
