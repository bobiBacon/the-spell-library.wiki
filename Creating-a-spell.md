# Creating the spell class
The first step to create your spell is to create a spell class. Spells are usualy splited into two classes, like Items or Blocks. The first one is a SpellDef, which is the same class for every spell and contains attributes to define the spell. The second one in the spell class itself, which holds the behaviour of the spell. It is this class that we will be creating here.
```java
public class ExampleSpell extends Spell{
    protected ExampleSpell(SpellDef<? extends Spell> type, World world, LivingEntity player, ExampleSpell template) {
        super(type, world, player, template);
    }

    ExampleSpell() {

    }

    @Override
    public Spell createFromTemplate(SpellDef<? extends Spell> type, World world, LivingEntity user) {
        return new ExampleSpell(type,world,user,this);
    }
}
```
Those methodes and constructor are absolutly requiered.
This is the more basic implementation of the Spell class. However, it does nothing at the moment. We can give behavior to our spell by overriding the ```cast``` methode:
```java
   @Override
    protected void cast(BlockPos pos) {
        super.cast(pos);
        user.sendMessage(Text.of("This is an example spell"));
    }
```
# Registering
The next step of this creation will be to register this spell, as you do for every other elements in minecraft modding. We will register the ```SpellDef```, which contains a template to create instances of the spell. This allows to have multiple spell definitions that have the same kind of behaviour to have a single spell class. For example, we could create a class named ```HealingSpell```, and have a "minor heal" and a "major heal" spells. This will be developped more in a following chapter.
In an utility class, copy this code, specifing your mod id and the requiered mana to cast this spell:
```java
    public static final SpellDef<?> EXAMPLE= Registry.register(SpellRegistry.SPELL_TYPES,new Identifier(<MOD_ID>,"example"),
    new SpellDef<>(new ExampleSpell(),<mana>));

```
Then you can specify some properties to this spelldef.
```java
    public static final SpellDef<?> EXAMPLE= Registry.register(SpellRegistry.SPELL_TYPES,new Identifier(<MOD_ID>,"example"),
    new SpellDef<>(new ExampleSpell(),20)
    .setCooldown(60).useTinted2dSymbol(0x50FF50).setRarity(Rarity.EPIC));

```
# Adding Texture
A spells needs two textures: A simple one to draw onto the scroll containing the spell in GUI, and a regular one to represent the spell anywhere else.\ 
When registering a spell, you can specify if your spell uses a tinted texture to render in GUI on scroll by calling ```.useTinted2dSymbol(<tint>,<texture-id>) ```. You can specify a texture or use the default texture (no 2nd argument). Otherwise, the spell will use a custom texture that has to be located at ```assets/<mod-id>/textures/item/spell/<spell-id>_simple.png ```.\
Then, the generic texture should be located at ```assets/<mod-id>/textures/item/spell/<spell-id>_simple.png ```. If you want instead a custom path (to use the texture of an item for example), you can specify it by calling ```.customSymbolPath(<texture-id>) ```.

***
