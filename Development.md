# Development

## Release Process

1. Update version number

   - Open `addons/main/script_version.hpp`
   - Increment version numbers as appropriate following [Semantic Versioning](https://semver.org/)
   - Example: `#define MAJOR 1`, `#define MINOR 2`, `#define PATCH 3`

2. Build release

   - Run `hemtt release` in the root directory
   - This will create a new release in `.hemttout/release` including server keys
   - Verify the release was created successfully

3. Generate changelog

   - Using conventional commits, generate changelog:
     ```powershell
     conventional-changelog -p angular -i CHANGELOG.md -s
     ```
   - Review the generated changelog
   - Ensure all significant changes are included:
     - Features (feat:)
     - Bug fixes (fix:)
     - Breaking changes (BREAKING CHANGE:)
     - Performance improvements (perf:)
   - Manually add any missing information if needed

4. Test the release

   - Single player testing

     - Load mod in Arma 3 and verify version number
     - Run through basic functionality tests in editor
     - Check for script errors in RPT logs

   - Server testing

     - Configure test server:
       - Copy mod files to server's mods directory
       - Install server keys from `.hemttout/release/keys`
       - Add mod to server config (-mod= parameter)
     - Run server tests:
       - Start server and verify startup
       - Test with multiple connected clients
       - Verify mission-critical functions
       - Check multiplayer synchronization
       - Test mod compatibility
     - Review server logs for errors

   - Document and fix any issues found
   - Rebuild and retest if changes were needed

5. Create Steam Workshop release

   - In Arma 3 Tools Publisher:
     - Select the mod folder from `.hemttout/release`
     - Update thumbnail and screenshots if needed
     - Copy generated changelog to description
     - Set visibility and required items
     - Publish update

6. Create GitHub release

   - Create new release draft on GitHub
   - Set tag to v{MAJOR}.{MINOR}.{PATCH}
   - Copy the generated changelog as release notes
   - Attach built mod files from `.hemttout/release`
   - Publish release

7. Post-release tasks
   - Update wiki documentation with new features
   - Verify Steam Workshop page is current
   - Ensure CHANGELOG.md is committed to main branch
