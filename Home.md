using System;
using Microsoft.Xna.Framework;
using Terraria;
using Terraria.Graphics.Effects;
using Terraria.Graphics.Shaders;
using Terraria.ID;
using Terraria.UI;
using Terraria.ModLoader;

namespace RecipeForDisaster

{

class RecipeForDisaster : Mod
{

public RecipeForDisaster()
{
    Properties = new ModProperties()
{
                Autoload = true,
                AutoloadGores = true,
                AutoloadSounds = true
            };

}

public override void AddRecipes()
        {
     ModRecipe recipe = new ModRecipe(this);
recipe.AddIngredient(ItemID.ClayBlock);
recipe.needWater=true;
recipe.SetResult(ItemID.MudBlock);
recipe.AddRecipe();
        }

}

public override void AddRecipes()
       {
    ModRecipe recipe = new ModRecipe(this);
recipe.AddIngredient(ItemID.Gel, 25)
recipe.AddTile(ItemID.Solidifier)
recipe.SetResult(ItemID.PinkGel, 25)
recipe.AddRecipe();
       }

}