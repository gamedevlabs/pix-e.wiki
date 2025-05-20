# Test changes
- pull branch
- install new dependencies if necessary: ``pip install -r requirements.txt`` ``npm install``
- migrate databases if necessary: ``python manage.py migrate``
- run frontend & backend
- test changes described in the pr

# Look at code
go through the files that where changed and check for best practices and such:
- are nuxt ui components used in frontend?
- do models in the backend follow our given structure?
  - does it have the fields ``created_at``, ``updated_at``
- are there "exploding" files, classes or methods with many lines of code?
   - if yes, could it be refactored with separation of concerns?
- in a similar fashion, are there files, classes or methods that require comments/documentation?

