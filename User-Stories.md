# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/` page or landing page:
    * I would like to be able to enter my email, first name, last name, preferred profile picture, username, and password on a clearly laid out form after clicking either "New To Brrr? Sign Up!" or the Sign up button top-left.
    * I would like the website to log me in upon successful completion of the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/` page or landing page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-up form.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
* As a logged in user, I want to log out via an easy to find log out button in the navigation bar's user dropdown.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.
* Demo User
  * As an unregistered and unauthorized user, I would like an easy to find and clear button to allow me to visit the site as a guest without signing up 
  or logging in.
   * I can click on a Demo User button to log me in and allow me access as a normal user.
     * So that I can test the site's features and functionality without needing to stop and enter credentials.

# Journa-Gami Journals
## Feature: Create Journals
- [ ] 1. When a logged-in user clicks on the button to create a journal, they will be redirected to a form to create a journal.
- [ ] 2. While creating the journal, they can make the title of the journal and even upload an image to change the cover of the journal. They can even select some preset journal covers.
- [ ] 3. Error validations include having a proper image file and a title is required.
- [ ] 4. Once the user hits the submit button, the journal will be created.

## Feature: Viewing Journals
- [ ] 1. Logged-in users can view a collection of their journals.
- [ ] 2. Logged-in users can click on an individual journal and view all the entries inside of the journal.
- [ ] 3. When the user hovers over a journal, they should see some sort of animation.

## Feature: Editing Journals
- [ ] 1. Logged-in users will be able to edit their journals. When they click on a journal, they should see an edit button
- [ ] 2. Logged-in users can change the title and cover of their journal.
- [ ] 3. Error validations include having a proper image file and a title is required.

## Feature: Deleting Journals
- [ ] 1. Logged-in users will be able to delete their journals. When they click on a journal, they will see a delete button.
- [ ] 2. If the journal is deleted, delete all journal entries and images in those entries. 
- [ ] 3. The user will have to type a sentence to approve the deletion.

# Journa-Gami Entries

## Feature: Creating Entries
- [ ] 1. Logged-in users are able to create entries. When they click on a journal, they can add entries to that specific journal.
- [ ] 2. Items they can include in a journal entry are a title, description, mood, favorite, dates, time, and tags. Potential future inclusions are weather/location.
- [ ] 3. Users can submit these entries which will be added to their journal.

## Feature: Viewing Entries
- [ ] 1. Users can view entries simply by clicking on the corresponding journal.
- [ ] 2. Entries can even be searched through the tags they include in the journal.

## Feature: Editing Entries
- [ ] 1. Users can edit the entries that they have created.
- [ ] 2. They can change the title, mood, description, favorite, and tags for their entry.
- [ ] 3. The user has to be verified that they own this entry.

## Feature: Deleting Entries
- [ ] 1. Users can delete entries once they find an entry in a journal they no longer wish to keep.
- [ ] 2. Users must verify if they are sure they want to delete their entry.

# Journa-Gami Virtual Pet

## Feature: Creation of Virtual Pet
- [ ] 1. When users create an account, they will automatically be assigned a digital pet.
- [ ] 2. The user will be able to give it a name.

## Feature: Viewing a Virtual Pet
- [ ] 1. Throughout the whole website, the user will be able to see their virtual pet.
- [ ] 2. The virtual pet could be idle in the environment that they are in.
- [ ] 3. The user can tap on their virtual pet to see some dialogue.

## Feature: Editing a Virtual Pet
- [ ] 1. Users will be able to modify the name of their pet.
- [ ] 2. Users will be able to affect the virtual pet's happiness by feeding them using tickets. Tickets are granted when creating a daily entry.

# Journa-Gami Entry Images [Bonus TBA] 

## Feature: Create an Entry Image
- [ ] 1. Logged-in users can add images to their entries to give them more personality.
- [ ] 2. They can add up to four images to their entries.
- [ ] 3. Users can use image links or AWS to upload their images.

## Feature: View an Entry Image
- [ ] 1. When a user views an entry, they can see the images associated with the image as well.

## Feature: Edit an Entry Image
- [ ] 1. Users can choose to add more images to their entry as long as it doesn't exceed the limit.
- [ ] 2. Users can alternate to a different photo from a different spot if they so wish.

## Feature: Delete an Entry Image
- [ ] 1. Users can delete entry images from their entries with the ease of a button click.

# Journa-Gami Tags

## Feature: Create a Tag [Bonus TBA]
- [ ] 1. When users create an entry, they can add tags to their entry.
- [ ] 2. These tags will be stored in the database along with the owner 

## Feature: Viewing Tags
- [ ] 1. Users can view their tags with a search bar.
- [ ] 2. Once a tag is selected, a collection of entries with that tag will be displayed.

## Feature: Editing Tags
- [ ] 1. Users can change the name of their tags.
- [ ] 2. If the tag name is new and has not existed for that user, then a new tag for that user will be created.

## Feature: Deleting Tags
- [ ] 1. Users can delete tags from entries.
- [ ] 2. When a tag is deleted from an entry, that entry will no longer appear under the search of that pre-existing tag.


 




