import { useState } from 'react';
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";

export default function App() {
  const [image, setImage] = useState(null);
  const [result, setResult] = useState(null);

  const handleImageUpload = async (e) => {
    const file = e.target.files[0];
    setImage(URL.createObjectURL(file));
    // TODO: Send image to backend model
    setResult("અહીં પાકની બીમારીનું પરિણામ આવશે.");
  };

  return (
    <div className="p-6 max-w-xl mx-auto space-y-4">
      <h1 className="text-2xl font-bold text-center">કૃષિ રોગ ઓળખ સોફ્ટવેર</h1>

      <Card className="rounded-2xl shadow p-4">
        <CardContent className="space-y-4">
          <input type="file" accept="image/*" onChange={handleImageUpload} />

          {image && (
            <img src={image} alt="Uploaded" className="w-full rounded-xl" />
          )}

          {result && (
            <div className="p-4 bg-gray-100 rounded-xl text-center">
              {result}
            </div>
          )}

          <Button className="w-full rounded-2xl p-6 text-lg">વિશ્લેષણ કરો</Button>
        </CardContent>
      </Card>
    </div>
  );
}
