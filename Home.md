# Custom Animation 

There are four type of animation in android in new material design 

1. Touch feedback Animation 
2. Circular Animation 
3. Activity Transition 
4. Curve Animation 
5. View State Change Animation.

#####  Touch feedback Animation. 

To make touch feedback animation, write style 
<style name="SelectableItemTheme">
    <item name="colorControlHighlight">@color/ripple_color</item>
</style>
Then:
<style name="SelectableItemBackground">
    <item name="android:theme">@style/SelectableItemTheme</item>
    <item name="android:background">?attr/selectableItemBackground</item>
</style>
 and define that style in your Views

 


