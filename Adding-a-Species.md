This is a simple guide on how to add a Species into NHR.  
The guide assumes you know how to create [a simple mod](https://regalis11.github.io/BaroModDoc/Intro/ContentPackages.html) and [a character](https://regalis11.github.io/BaroModDoc/Editors/CharacterEditor.html), if not then see the linked guides.

# Creating a valid Character
The idea is that you should be able to import any type of character into the system and it should Just Work(TM), however to fit with the game's systems there are some requirements for opting into the system. It is simpler for most cases to just copy the human file and tweak it to your liking, however if you want to make something from scratch there are a few things you need to include.

## Character Requirements
TODO check thoroughly
- Must be Humanoid (resolving this is in progress)
- Must NOT have an `<ai />` element defined
- Must have `<Vars />` defined
- Must have `<MenuCategory />` and `<Pronouns />` defined
- Must have a `<HeadAttachents />` element defined (does not need any wearables?)

# Defining the species

Once you have your character defined, you will need to register them as a species. NHR leverages the ContentFile system to do this.

## `filelist.xml`
First, you need to mark NHR as a required dependency by adding it as one in `filelist.xml`. 
Ideally, you provide the workshop ID of the mod as well as a few names.  
Then, you include a path to an xml file that will actually define the species, like any other content file.  

An example of a completed `filelist.xml` would look something like this:
```xml
<contentpackage name="My lizard mod" corepackage="false">
  <Dependency identifier="nonhumanraces" names="Non-Human Races Base" steamappids="3232154341" order="Above" isoptional="false"/>
  <Character file="%ModDir%/Content/Characters/Lizardman/Lizardman.xml" />
  <Character file="%ModDir%/Content/Characters/Lizardmanhusk/Lizardmanhusk.xml" />
  <Species file="%ModDir%/Content/species.xml" />
</contentpackage>
```
Note how the species is only being defined AFTER the character files. This is required for the file to load properly.

## Your `species.xml`
Create an XML file at the location you specified in `filelist.xml`.  
For the purposes of this tutorial, this file only needs to be a two-liner, however it is possible to create more complex registrations.  
The only parameter you need to define a species is `identifier`, which should be set to the `speciesName` of the character.

The simplest way to register a species is like this:
```xml
<?xml version="1.0" encoding="utf-8"?>
<species identifier="lizardman" />
```
That's it. Loading the mod now should allow you to select the character.  

If you want to add multiple species, you can mount many at once with this pattern:
```xml
<?xml version="1.0" encoding="utf-8"?>
<speciesgroup>
  <species identifier="fishperson" />
  <species identifier="britishperson" />
  <species identifier="seagull" />
</speciesgroup>
```

If a species has some kind of special configuration required, such as needing to opt-out of Human's affliction system, you can define them using child elements in the species like this:
```xml
<?xml version="1.0" encoding="utf-8"?>
<species identifier="robot">
  <DisablesDefaultAfflictions />
</species>
```
The format for these elements will depend on the configuration.