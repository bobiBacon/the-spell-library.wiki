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