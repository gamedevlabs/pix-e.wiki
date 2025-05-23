A pull request review should not take much longer than 30 minutes. The point is to find the sweetspot between error prevention and time investment.

# Test changes
- Pull branch
- Install new dependencies if necessary: ``pip install -r requirements.txt`` ``npm install``
- Migrate databases if necessary: ``python manage.py migrate``
- Run frontend & backend
- Test changes described in the PR
- Are the frontend changes responsive and generally ok looks-wise?

# Look at code
Go through the files that where changed and check for best practices and such:
- Are NuxtUI components used in frontend?
- Are the import statements necessary in the frontend? (e.g. composables, components and so on are auto-imported in nuxt)
- Do models in the backend follow our given structure?
  - Do they have the fields ``created_at``, ``updated_at``
- Are there "exploding" files, classes or methods with many lines of code?
   - If yes, could it be refactored with separation of concerns?
- In a similar fashion, are there files, classes or methods that require comments/documentation?
- Are there outdated files that should be deleted?
- Is there code that has been commented out that can instead be deleted?
- ...

