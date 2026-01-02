# .github-workflows-ci.yml
name: CI Workflow

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Install dependencies
        run: echo "npm install" # Емуляція, якщо немає package.json

      - name: Run tests
        run: echo "Running tests..." > build.log

      - name: Save build log
        run: echo "Build completed at $(date)" >> build.log

      - name: Upload Artifact
        uses: actions/upload-artifact@v4
        with:
          name: build-log
          path: build.log
