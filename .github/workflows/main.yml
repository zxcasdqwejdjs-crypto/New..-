name: jar
on: [push, workflow_dispatch]
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.10'
      - run: unzip -q ember-utils.zip
      - run: gradle build -p ember
      - run: gh release create "v${{ github.run_number }}" ember/build/libs/ember-utils-1.0.0.jar --title "Ember Utils v${{ github.run_number }}" --notes "Minecraft 1.21.1 Fabric"
        env:
          GH_TOKEN: ${{ github.token }}
