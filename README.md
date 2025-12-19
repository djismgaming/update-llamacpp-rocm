# update-llamacpp-rocm

A lightweight PowerShell helper script for updating the **llamacpp** library to work with ROCm GPUs on Windows.

## Features

- Detects installed ROCm drivers and compatible `llamacpp` binaries.  
- Downloads the latest ROCm‑compatible `llamacpp` release.  
- Replaces the existing `llamacpp` library in your environment.

## Environment this is used on

- AMD Ryzen 5 5600X
- AMD Radeon RX 6800 16GB (Reference design by Sapphire)
- 32 GB DDR4 - 3600 MHz

## Usage

```powershell
# Download the script
Invoke-WebRequest -Uri https://raw.githubusercontent.com/your-org/update-llamacpp-rocm/main/update-llamacpp-rocm.ps1 -OutFile update-llamacpp-rocm.ps1

# Run the script
.\update-llamacpp-rocm.ps1
```

> **Note:** The script requires **PowerShell 7+** and **Administrative privileges** if you need to modify system paths.

## Requirements

- Windows 11 or Windows 10  
- ROCm drivers installed  
- PowerShell 7+

## Contributing

Pull requests are welcome. Please open an issue first to discuss your changes.

## License

This project is licensed under the terms of the [MIT License](LICENSE).