![Arsen, iOS developer in Almaty, Kazakhstan. A swift flies over the mountains.](assets/Arsen.webp)

I'm **Arsen**, an **iOS developer** based in Almaty. I build apps with Swift, SwiftUI and The Composable Architecture (TCA). I'm in my final year at Kazakh-British Technical University and looking for an iOS role.

[![BIRGE. Blue for passengers, navy for drivers.](assets/BIRGE.webp)](https://github.com/Arsench1kk/birge-ios)

**[BIRGE](https://github.com/Arsench1kk/birge-ios)** is my bachelor's thesis on shared commutes. I'm building iOS apps for passengers and drivers.

**What if the driver arrives while the passenger is offline?** When the WebSocket reconnects, the [ride reducer](https://github.com/Arsench1kk/birge-ios/blob/9df8ccc4dc5b36e50d1173e0b1c87de759e597c9/BIRGEPassenger/BIRGEPassenger/Features/Ride/RideFeature.swift#L235-L248) fetches the latest trip state. An [XCTest case](https://github.com/Arsench1kk/birge-ios/blob/9df8ccc4dc5b36e50d1173e0b1c87de759e597c9/BIRGEPassenger/BIRGEPassengerTests/RideFeatureTests.swift#L183-L221) checks the request and the updated arrival time.

How many requests can we fit into a week? I [compare CP-SAT with heuristics](https://github.com/Arsench1kk/birge-ios/blob/267af69cc6bbb712915353603bd2c564e75a58d9/matching-lab/docs/experiments/stage5/report.md) in Python using synthetic trip requests.

![Qazaq Bilim. At an Almaty market, a learner asks how much a kilo of apples costs.](assets/Qazaq-Bilim.webp)

**Qazaq Bilim** helps people practise Kazakh through everyday conversations. I led development and coordinated our team's work. In one lesson, learners ask a market vendor about apple prices, agree on a weight and check the total.

[![SkillSwap. Two koi swimming in opposite directions represent teaching and learning.](assets/SkillSwap.webp)](https://github.com/Arsench1kk/SkillSwap)

**[SkillSwap](https://github.com/Arsench1kk/SkillSwap)** lets people teach one skill and learn another. I helped build the matching and booking flows for our prototype. I also [fixed a search bug](https://github.com/Arsench1kk/SkillSwap/pull/121) that erased text when someone started typing before React finished loading.
