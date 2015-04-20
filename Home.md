I'm using this as a space to document the weird things that happened while I was doing LD32. Not like spacecraft landing or anything, just bugs with Flaxen and such.

### Flaxen
* I added a Size component to a bitmap text entity and the text appeared upside down! Not sure what that was about.
* [REPORTED] Monospaced bitmap text could not determine the space width.
* In putting together nested component sets I'm realizing I have a inconsistencies about where I need strings and where I need the object that the string represents. For example, addSet() wants a component set, whereas it feels more natural to supply a set name in this case. Hrm. Ah nevermind, that's a weird way of reporting that I have the wrong enum value for the VerticalTextAlign field.
* I'd like to dump entities to console by default.
* You can do some neat stuff by sharing transform components and then position sub entities using Offset, but it's very limiting. Flaxen really needs a more robust solution for cascading transforms.
* Some images were arbitrarily not displaying on the Mac target. I can't roll back to HaxePunk 2.5.3 without also rolling back OpenFL and Lime, and in any case I'm not willing to spend that effort. I'll just focus on the Flash target for now. `FIXED by using -Dlegacy.`
* Neko targets puke with an `Invalid field access : length` if you try to assign a number to a String by casting it. Weird.
* Tweens and ActionQueues do not integrate nicely. For example, if you create a new Tween with `f.newTween`, then create an action queue `f.newActionQueue().waitForProperty(tween, "complete", true)...` the tween may be destroyed before the actionQueue can process it. Technically that will still work because the tween object can exists beyond the life of its Entity, but its nonintuitive and weird. Consider adding better Tween integration, say with `aq.addTween` that automatically waits for it and cleans it up. 
* What if an action that creates an object is needed by the next action?
* Tweens are not useful if you want to start and end at the same place, say a wobble or a shake. You have to set up a back and forth loop, and then stop after one loop. Not intuitive. Tweens are also not easy to connive into continuous clockwise rotations (unless you like your rotation angle getting ever larger and larger).
* Instead of demandEntity, maybe use getSingleton? Just assume that if you're calling it a singleton, there should be exactly one and if there isn't that's an error. Also demandRemoveEntity is pretty garbled mouthful. Is it really that useful of a method?
* I'm still waffling about the idea that methods that work directly on entities should be moved to a mix-in. But I'm coming to feel that most of the methods could be improved with by accepting a string entity name or an Entity instance. Maybe `abstract EntityId(Entity) { ...fromString(s:String) { return f.getEntity(s); }}` but I'm at a bit of a loss how to supply the service/context f to the abstract type. The other way is function type parameters, but that's more boilerplate. `function removeEntity<T:(Entity,String)>(id:T) { ash.removeEntity(Std.is(id,String)?getEntity(id):id); }`

### Haxe Sublime Package
 * This thing just doesn't want to work consistently. I had it working last week. It has trouble finding the Project file, the hotkey fails to trigger the build list, and when it is working the lookups have an annoying delay to them. Harumph.

### Haxe
 * I was getting these weird messages every time I ran Haxe inside Sublime or ran neko on the command-line, complaints about the Z3ta+2 audio unit. That's a synthesizer plug-in I use in Renoise. I had recently installed it and never got this error, let alone while I was doing other things unrelated to it. I guess lime/OpenAL makes a review of plug-ins at startup, although that's silly to me. The error was regarding the AU's Info.Plist. It didn't seem to like the AudioComponents section. After some searching, I got the feeling this had something to do with a change in the plist format over time, and I removed the unhappy section. The messages went away and Z3ta+2 still works.
 * Neko has become slooooow. Not sure what's going on.