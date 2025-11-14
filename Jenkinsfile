pipeline {
    agent { label 'windows' }

    options {
        timestamps()
    }

    parameters {
        string(
            name: 'FILE_PATTERN',
            defaultValue: '*.txt',
            description: 'File name or wildcard under C:\\Zipped (e.g. report.txt or *.log)'
        )
        string(
            name: 'PACKAGE_NAME',
            defaultValue: 'zipped-package',
            description: 'Base name for the ZIP file'
        )
        string(
            name: 'EXTRA_OUTPUT_PATH',
            defaultValue: '',
            description: 'Optional folder to ALSO copy the ZIP to (e.g. C:\\Shared\\Zips). Leave blank to skip.'
        )
    }

    environment {
        SOURCE_ROOT = 'C:\\Zipped'
    }

    stages {
        stage('Show settings') {
            steps {
                echo "Source root: ${env.SOURCE_ROOT}"
                echo "File pattern: ${params.FILE_PATTERN}"
                echo "Package name: ${params.PACKAGE_NAME}"
                echo "Extra output path: ${params.EXTRA_OUTPUT_PATH}"
            }
        }

        stage('Prepare demo files (if empty)') {
            steps {
                powershell '''
                    $root = $env:SOURCE_ROOT

                    if (-not (Test-Path $root)) {
                        Write-Host "Source root $root does not exist. Creating it."
                        New-Item -ItemType Directory -Path $root | Out-Null
                    }

                    $files = Get-ChildItem -Path $root -File -Recurse -ErrorAction SilentlyContinue
                    if (-not $files) {
                        Write-Host "No files found in $root. Creating some demo files..."
                        1..3 | ForEach-Object {
                            "Demo file $_" | Out-File -FilePath (Join-Path $root "demo_file_$_.txt")
                        }
                    } else {
                        Write-Host "Found $($files.Count) existing files in $root."
                    }
                '''
            }
        }

        stage('Create ZIP package') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    $root      = $env:SOURCE_ROOT
                    $pattern   = $env:FILE_PATTERN
                    $pkgName   = $env:PACKAGE_NAME
                    $extraOut  = $env:EXTRA_OUTPUT_PATH
                    $workspace = $env:WORKSPACE

                    $searchPath = Join-Path $root $pattern
                    Write-Host "Looking for files matching '$pattern' under $root"
                    $files = Get-ChildItem -Path $searchPath -File -Recurse -ErrorAction SilentlyContinue

                    if (-not $files) {
                        Write-Error "No files found for pattern '$pattern' under $root"
                    }

                    $outputDir = Join-Path $workspace "artifacts"
                    if (-not (Test-Path $outputDir)) {
                        New-Item -ItemType Directory -Path $outputDir | Out-Null
                    }

                    $timestamp = Get-Date -Format "yyyyMMdd_HHmmss"
                    $zipPath   = Join-Path $outputDir ("{0}_{1}.zip" -f $pkgName, $timestamp)

                    Write-Host "Zipping $($files.Count) file(s) to $zipPath"

                    if (Test-Path $zipPath) {
                        Remove-Item $zipPath -Force
                    }

                    Compress-Archive -Path $files.FullName -DestinationPath $zipPath

                    Write-Host "ZIP created at $zipPath"

                    # Optional: also copy ZIP to an external folder
                    if ($extraOut -and $extraOut.Trim().Length -gt 0) {
                        if (-not (Test-Path $extraOut)) {
                            Write-Host "Extra output path $extraOut does not exist. Creating it."
                            New-Item -ItemType Directory -Path $extraOut -Force | Out-Null
                        }

                        $destZip = Join-Path $extraOut (Split-Path $zipPath -Leaf)
                        Copy-Item -Path $zipPath -Destination $destZip -Force
                        Write-Host "ZIP also copied to $destZip"
                    }
                '''
            }
        }

        stage('Archive ZIP for download') {
            steps {
                archiveArtifacts artifacts: 'artifacts/*.zip', fingerprint: true
            }
        }
    }
}
