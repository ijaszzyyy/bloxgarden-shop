# bloxgarden-shop
Reasonable price pet's sells here
import { useState } from "react"; import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button"; import { Coins } from "lucide-react";

export default function Marketplace() { const [shekels, setShekels] = useState(500); const [pets, setPets] = useState([ { id: 1, name: "Disco Bee", rarity: "Divine", price: 400, image: "🐝" }, { id: 2, name: "T-Rex", rarity: "Divine", price: 600, image: "🦖" }, { id: 3, name: "Corrupted Kitsune", rarity: "Prismatic", price: 800, image: "🦊" }, { id: 4, name: "Brontosaurus", rarity: "Divine", price: 550, image: "🦕" }, ]);

const buyPet = (pet) => { if (shekels >= pet.price) { setShekels(shekels - pet.price); alert(You bought ${pet.name}!); } else { alert("Not enough shekels!"); } };

return ( <div className="min-h-screen bg-gradient-to-br from-purple-900 via-gray-900 to-black text-white p-6"> <header className="flex justify-between items-center mb-8"> <h1 className="text-3xl font-bold">🌱 Blox Garden Marketplace</h1> <div className="flex items-center gap-2 text-yellow-400"> <Coins /> {shekels} Shekels </div> </header>

<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
    {pets.map((pet) => (
      <Card key={pet.id} className="bg-gray-800 rounded-2xl shadow-xl hover:shadow-2xl transition">
        <CardContent className="flex flex-col items-center p-6">
          <div className="text-6xl mb-4">{pet.image}</div>
          <h2 className="text-xl font-bold">{pet.name}</h2>
          <p className="text-sm text-gray-400">Rarity: {pet.rarity}</p>
          <p className="text-yellow-400 font-semibold mt-2">💰 {pet.price} Shekels</p>
          <Button onClick={() => buyPet(pet)} className="mt-4 w-full bg-purple-600 hover:bg-purple-700">
            Buy
          </Button>
        </CardContent>
      </Card>
    ))}
  </div>
</div>

); }

