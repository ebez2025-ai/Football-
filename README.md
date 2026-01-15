import { useState, useEffect } from "react";

export default function FootballTapGame() {
  const [ballY, setBallY] = useState(300);
  const [goalieX, setGoalieX] = useState(120);
  const [shooting, setShooting] = useState(false);
  const [level, setLevel] = useState(1);
  const [message, setMessage] = useState("Tap to Shoot ⚽");

  // Move goalie left-right (harder each level)
  useEffect(() => {
    let direction = 1;
    const interval = setInterval(() => {
      setGoalieX((prev) => {
        const speed = 10 + level * 3;
        let next = prev + speed * direction;
        if (next > 260 || next < 0) {
          direction *= -1;
          next = prev + speed * direction;
        }
        return Math.max(0, Math.min(260, next));
      });
    }, 200);

    return () => clearInterval(interval);
  }, [level]);

  // Shoot animation
  useEffect(() => {
    if (!shooting) return;

    const interval = setInterval(() => {
      setBallY((y) => y - 20);
    }, 50);

    return () => clearInterval(interval);
  }, [shooting]);

  // Check goal
  useEffect(() => {
    if (ballY <= 40) {
      setShooting(false);

      if (goalieX < 100 || goalieX > 160) {
        setMessage("GOAL! 🎉 Next Level");
        setLevel((l) => l + 1);
      } else {
        setMessage("SAVED! ❌ Try Again");
      }

      setTimeout(() => {
        setBallY(300);
        setMessage("Tap to Shoot ⚽");
      }, 1000);
    }
  }, [ballY, goalieX]);

  const shoot = () => {
    if (!shooting) {
      setShooting(true);
      setMessage("SHOOT! ⚡");
    }
  };

  return (
    <div
      onClick={shoot}
      style={{
        width: 320,
        height: 400,
        border: "3px solid green",
        position: "relative",
        background: "#2ecc71",
        overflow: "hidden",
        userSelect: "none",
        touchAction: "manipulation",
      }}
    >
      <h3 style={{ textAlign: "center", margin: 5 }}>
        Level {level}
      </h3>

      <div
        style={{
          position: "absolute",
          top: 20,
          left: goalieX,
          width: 60,
          height: 20,
          background: "black",
        }}
      />

      <div
        style={{
          position: "absolute",
          bottom: ballY,
          left: 145,
          width: 30,
          height: 30,
          borderRadius: "50%",
          background: "white",
        }}
      />

      <p
        style={{
          position: "absolute",
          bottom: 5,
          width: "100%",
          textAlign: "center",
          fontWeight: "bold",
        }}
      >
        {message}
      </p>
    </div>
  );
}
