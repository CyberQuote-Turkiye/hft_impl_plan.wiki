
# AlgoSrc Project - Class Diagrams

## 1. Core Components Class Diagram - Instruments Hierarchy

```mermaid
classDiagram
    class Instrument {
        <<abstract>>
        -instrumentId: unsigned long
        -name: string
        -longName: string
        -isin: string
        -financialProduct: FinancialProduct
        -currency: string
        -decimalPrice: unsigned short
        -underlyingId: unsigned long
        -priceRange: PriceRange
        -priceDivider: double
        -lastPrice: double
        -openingPrice: double
        -highestPrice: double
        -lowestPrice: double
        -prevClosePrice: double
        -maximumValue: unsigned long long
        -part: int
        -market: int
        -priceChangeNotifier: Notifier
        
        +orderbookInitialized()* void
        +isValidPrice(price: long) bool
        +getUpperPriceLimit() long
        +getLowerPriceLimit() long
        +updatePrice(newPrice: double, quantity: unsigned long long) void
        +subscribePriceChange(subscriber: S*) void
        +unsubscribePriceChange(subscriber: S*) void
        +subscribeTradeMessage(subscriber: Subscriber*)* void
        +usubscribeTradeMessage(subscriber: Subscriber*)* void
        +getInstrumentId() unsigned long
        +getName() string
        +getLongName() string
        +getFinancialProduct() FinancialProduct
        +isWarrant() bool
        +isEquity() bool
        +isFuture() bool
        +isIndex() bool
    }

    class TradableInstrument {
        -market: MarketType
        -partitionId: unsigned short
        -marketbook: Marketbook
        -accountbooks: map~string_Userbook*~
        -stateName: string
        -stateChangeNotifier: Notifier
        -headerChangeNotifier: Notifier
        
        +addUserbook(obId: long, account: string, strategyId: string, strategyType: StrategyType) bool
        +orderbookInitialized() void
        +getValidPrice(dPrice: double, roundType: RoundType) long
        +isValidPrice(price: long) bool
        +isContinuousSession() bool
        +isOffHourOrders() bool
        +addOrder(order: AddOrder) void
        +executeOrder(order: OrderExecute) void
        +deleteOrder(order: OrderDelete) void
        +orderAccepted(order: OrderAccepted) void
        +orderExecuted(order: OrderExecuted) void
        +orderCanceled(order: OrderCanceled) void
        +orderRejected(order: OrderRejected) void
        +cancelSingleOrder(...) void
        +cancelAllOrders(...) void
        +getOrderbook() Marketbook
        +getOrderbook(exchangeInfo: string, strategyId: string, strategyType: StrategyType) Userbook
        +getPriceStep(price: long) long long
        +isSpot() bool
        +isDerivative() bool
    }

    class DerivedInstrument {
        <<abstract>>
        -underlying: InstrumentPtr
        
        +getUnderlying() InstrumentPtr
        +getStrike() double
        +getMaturity() Date
    }

    class Equity {
        +getMarketCap() double
        +getSector() string
    }

    class Future {
        -contractSize: double
        -expiryDate: Date
        
        +getContractSize() double
        +getExpiryDate() Date
    }

    class Option {
        -strike: double
        -optionType: OptionType
        -expiryDate: Date
        
        +getStrike() double
        +getOptionType() OptionType
        +isCall() bool
        +isPut() bool
    }

    class Warrant {
        -conversionRatio: double
        -strike: double
        -warrantType: WarrantType
        
        +getConversionRatio() double
        +getStrike() double
        +getWarrantType() WarrantType
    }

    class FictiveInstrument {
        <<abstract>>
    }

    class Index {
        -constituents: vector~InstrumentPtr~
        -weights: vector~double~
        
        +addConstituent(instrument: InstrumentPtr, weight: double) void
        +getConstituents() vector~InstrumentPtr~
        +calculateValue() double
    }

    class UnderlyingInstrument {
        <<abstract>>
    }

    Instrument <|-- TradableInstrument
    Instrument <|-- FictiveInstrument
    TradableInstrument <|-- DerivedInstrument
    TradableInstrument <|-- Equity
    DerivedInstrument <|-- Future
    DerivedInstrument <|-- Option
    DerivedInstrument <|-- Warrant
    FictiveInstrument <|-- Index
    Instrument <|-- UnderlyingInstrument
    
    DerivedInstrument --> Instrument : underlying
    Index --> Instrument : constituents
```

## 2. Strategy Pattern Implementation

```mermaid
classDiagram
    class Manager {
        #mutexStartStop: mutex
        #running: atomic~bool~
        #worker: thread
        
        +start() void
        +stop() void
        +isRunning() bool
        #workAsyncron()* void
        #startProperly() void
        #exitProperly() void
    }

    class IStrategy {
        <<interface>>
        +setCommand(strategyCommand: BaseStrategyCommandPtr)* void
        +setBalance(setBalanceCommand: SetBalanceCommand) grpc::Status
        +deletePackage(packageToken: string, status: bool) void
        +updatePackage(packageCommand: PackageCommand) void
        +executeUnderlying(passiveUnderlyingCommand: PassiveUnderlyingCommand) grpc::Status
        +sendAllPackages() void
        +sendSnapshotOfStrategy() void
        +getSettings()* BaseStrategyCommandPtr
        +trackerStopped(strategyKey: string) void
        +notifiedForSummaryChanges(subscriber: SubscriberPtr) void
    }

    class BaseStrategy~InstrumentType_CommandType~ {
        <<template>>
        #creationTime: unsigned long
        #instrumentPtr: InstrumentTypePtr
        #commandPtr: CommandTypePtr
        #commandPtrMutex: mutex
        #orderType: MyOrderType
        #strategyCommandNotifier: Notifier
        -notifyStatusChange: Notifier
        
        +BaseStrategy(instr: InstrumentTypePtr, strategyCommand: CommandTypePtr, type: MyOrderType)
        +getSettings() BaseStrategyCommandPtr
        +setCommand(strategyCommand: BaseStrategyCommandPtr) void
        +workAsyncron() void
        +subscribe(subscriber: Subscriber) void
        #doPeriodicChecks()* void
        #beforePeriodicChecks() void
        #afterPeriodicChecks() void
        #startProperly() void
        #exitProperly() void
        #getPosition(onlyCurrentPosition: bool) long long
        #cancelSingleOrder(side: Side, price: long, quantity: unsigned long long) void
        #cancelAllBuyOrders() void
        #cancelAllSellOrders() void
        #cancelAllOrders() void
        #hasMessage(subscriber: Subscriber) bool
    }

    class MovingAverageTracker {
        -maCalculator: MovingAverageCalculator
        -targetOrderController: MATargetOrderController
        -priceSubscriber: Subscriber
        -tradeSubscriber: Subscriber
        
        +doPeriodicChecks() void
        +beforePeriodicChecks() void
        +afterPeriodicChecks() void
        -calculateSignal() void
        -executeOrders() void
    }

    class ArbitrageTracker {
        -arbitrageData: ArbitrageData
        -priceSubscriber: Subscriber
        
        +doPeriodicChecks() void
        -checkArbitrageOpportunity() void
        -executeArbitrage() void
    }

    class WarrantTracker {
        -warrantInstrument: WarrantPtr
        -underlyingInstrument: InstrumentPtr
        -bsCalculator: WarrantEuropeanFormula
        
        +doPeriodicChecks() void
        -calculateTheoreticalPrice() void
        -checkMispricing() void
    }

    class TradeByVolume {
        -volumeThreshold: unsigned long long
        -volumeTracker: VolumeTracker
        
        +doPeriodicChecks() void
        -checkVolumeSignal() void
    }

    class FundTracker {
        -fundData: FundData
        -underlyingBasket: vector~InstrumentPtr~
        
        +doPeriodicChecks() void
        -trackFundPerformance() void
    }

    class BasketArbitrageTracker {
        -basketPackages: vector~BasketPackage~
        -basketParameters: BasketParameters
        
        +doPeriodicChecks() void
        -checkBasketArbitrage() void
    }

    Manager <|-- IStrategy
    IStrategy <|.. BaseStrategy~InstrumentType_CommandType~
    BaseStrategy~InstrumentType_CommandType~ <|-- MovingAverageTracker
    BaseStrategy~InstrumentType_CommandType~ <|-- ArbitrageTracker
    BaseStrategy~InstrumentType_CommandType~ <|-- WarrantTracker
    BaseStrategy~InstrumentType_CommandType~ <|-- TradeByVolume
    BaseStrategy~InstrumentType_CommandType~ <|-- FundTracker
    BaseStrategy~InstrumentType_CommandType~ <|-- BasketArbitrageTracker
    
    BaseStrategy~InstrumentType_CommandType~ --> Instrument : instrumentPtr
    BaseStrategy~InstrumentType_CommandType~ --> BaseStrategyCommand : commandPtr
```

## 3. Manager Subsystem

```mermaid
classDiagram
    class Manager {
        #mutexStartStop: mutex
        #running: atomic~bool~
        #worker: thread
        
        +start() void
        +stop() void
        +isRunning() bool
        #workAsyncron()* void
        #startProperly() void
        #exitProperly() void
    }

    class OrderbookManager {
        <<singleton>>
        -instance: OrderbookManager*
        -instrumentsMap: unordered_map~unsigned_long_InstrumentPtr~
        -instrumentsMutex: shared_mutex
        
        +getInstance() OrderbookManager&
        +addInstrument(instrument: InstrumentPtr) void
        +getInstrument(instrumentId: unsigned long) InstrumentPtr
        +removeInstrument(instrumentId: unsigned long) void
        +cancelSingleOrder(instrument: Instrument, ...) void
        +cancelAllOrders(instrument: Instrument, ...) void
        +sendOrder(instrument: Instrument, ...) void
        +workAsyncron() void
    }

    class StrategyManager {
        <<singleton>>
        -instance: StrategyManager*
        -strategies: unordered_map~string_IStrategyPtr~
        -strategiesMutex: shared_mutex
        
        +getInstance() StrategyManager&
        +addStrategy(strategyKey: string, strategy: IStrategyPtr) void
        +removeStrategy(strategyKey: string) void
        +getStrategy(strategyKey: string) IStrategyPtr
        +stopAllStrategies() void
        +workAsyncron() void
    }

    class OuchManager {
        <<singleton>>
        -instance: OuchManager*
        -ouchClient: OuchClient
        -messageQueue: ConcurrentQueue~OuchMessage~
        
        +getInstance() OuchManager&
        +sendOrder(order: OrderMessage) void
        +cancelOrder(order: CancelMessage) void
        +replaceOrder(order: ReplaceMessage) void
        +workAsyncron() void
        -processOutgoingMessages() void
        -processIncomingMessages() void
    }

    class GUIManager {
        <<singleton>>
        -instance: GUIManager*
        -strategySubscribers: vector~SubscriberPtr~
        
        +getInstance() GUIManager&
        +notifiedForStrategyCommands(notifier: Notifier) void
        +registerSubscriber(subscriber: SubscriberPtr) void
        +workAsyncron() void
    }

    class SettingsManager {
        <<singleton>>
        -instance: SettingsManager*
        -configurationManager: ConfigurationManager
        
        +getInstance() SettingsManager&
        +loadSettings() void
        +saveSettings() void
        +getSetting(key: string) string
        +setSetting(key: string, value: string) void
    }

    class HistoryManager {
        -historyData: vector~HistoricalData~
        -volatilityLogReader: VolatilityLogReader
        
        +loadHistoricalData(instrumentId: unsigned long) void
        +getHistoricalData(instrumentId: unsigned long) vector~HistoricalData~
        +calculateVolatility(instrumentId: unsigned long) double
        +workAsyncron() void
    }

    class ItchSdkManager {
        -itchClient: ItchClient
        -messageSubscribers: vector~SubscriberPtr~
        
        +subscribeToMessages(subscriber: SubscriberPtr) void
        +unsubscribeFromMessages(subscriber: SubscriberPtr) void
        +workAsyncron() void
        -processMarketData() void
    }

    Manager <|-- OrderbookManager
    Manager <|-- StrategyManager
    Manager <|-- OuchManager
    Manager <|-- GUIManager
    Manager <|-- SettingsManager
    Manager <|-- HistoryManager
    Manager <|-- ItchSdkManager
    
    OrderbookManager --> Instrument : manages
    StrategyManager --> IStrategy : manages
    OuchManager --> OuchClient : uses
    ItchSdkManager --> ItchClient : uses
```

## 4. Command Pattern Implementation

```mermaid
classDiagram
    class BaseCommand {
        #commandType: Commands
        #orderbookId: unsigned long
        #exchangeInfo: string
        #strategyId: string
        #strategyType: StrategyType
        #current: char*
        
        +BaseCommand()
        +BaseCommand(message: Map~string_Any~)
        +BaseCommand(cmdType: unsigned short, obId: unsigned long, exchInfo: string, strategyId: string, strategyType: StrategyType)
        +getType() Commands
        +getOrderbookId() unsigned long
        +getExchangeInfo() string
        +getStrategyId() string
        +getStrategyType() StrategyType
        +getStrategyKey() string
        +setBaseCommand(c: char) void
        +setOrderbookId(orderbookId: unsigned long) void
        +setStrategyId(strategyId: string) void
        +setExchangeInfo(exchangeInfo: string) void
        +setStrategyType(type: StrategyType) void
        +toClientMessage(response: FetchCommandResponse) void
    }

    class BaseOrderCommand {
        <<abstract>>
        #side: Side
        #price: long
        #quantity: unsigned long long
        #orderType: OrderType
        
        +getSide() Side
        +getPrice() long
        +getQuantity() unsigned long long
        +getOrderType() OrderType
    }

    class BaseStrategyCommand {
        <<abstract>>
        #started: bool
        #stopLoss: double
        #takeProfit: double
        #maxPosition: long long
        
        +isStarted() bool
        +start() void
        +stop() void
        +getStopLoss() double
        +getTakeProfit() double
        +getMaxPosition() long long
        +toString()* string
    }

    class CancelAllCommand {
        -side: Side
        -orderTypes: list~MyOrderType~
        
        +getSide() Side
        +getOrderTypes() list~MyOrderType~
        +execute() void
    }

    class ReplaceCommand {
        -originalOrder: OrderPtr
        -newPrice: long
        -newQuantity: unsigned long long
        
        +getOriginalOrder() OrderPtr
        +getNewPrice() long
        +getNewQuantity() unsigned long long
        +execute() void
    }

    class MovingAverageTrackerCommand {
        -period: int
        -threshold: double
        -volumeMultiplier: double
        
        +getPeriod() int
        +getThreshold() double
        +getVolumeMultiplier() double
        +toString() string
    }

    class ArbitrageTrackerCommand {
        -maxSpread: double
        -minProfitThreshold: double
        -hedgeRatio: double
        
        +getMaxSpread() double
        +getMinProfitThreshold() double
        +getHedgeRatio() double
        +toString() string
    }

    class WarrantTrackerCommand {
        -deltaThreshold: double
        -gammaThreshold: double
        -vegaThreshold: double
        
        +getDeltaThreshold() double
        +getGammaThreshold() double
        +getVegaThreshold() double
        +toString() string
    }

    class TradeByVolumeCommand {
        -volumeThreshold: unsigned long long
        -timeWindow: int
        -multiplier: double
        
        +getVolumeThreshold() unsigned long long
        +getTimeWindow() int
        +getMultiplier() double
        +toString() string
    }

    BaseCommand <|-- BaseOrderCommand
    BaseCommand <|-- BaseStrategyCommand
    BaseOrderCommand <|-- CancelAllCommand
    BaseOrderCommand <|-- ReplaceCommand
    BaseStrategyCommand <|-- MovingAverageTrackerCommand
    BaseStrategyCommand <|-- ArbitrageTrackerCommand
    BaseStrategyCommand <|-- WarrantTrackerCommand
    BaseStrategyCommand <|-- TradeByVolumeCommand
```

---

# Architecture Summary

This algoSrc project implements a **sophisticated algorithmic trading system** with the following key architectural features:

## Design Patterns Used

### 1. **Singleton Pattern**
- `Application`, `OrderbookManager`, `StrategyManager`, `OuchManager`, `GUIManager`, `SettingsManager`
- Ensures single instance of critical system components

### 2. **Strategy Pattern**
- `IStrategy` interface with multiple concrete implementations
- Allows runtime strategy selection and configuration
- Strategies: MovingAverage, Arbitrage, Warrant, TradeByVolume, Fund, BasketArbitrage

### 3. **Observer Pattern**
- `Notifier<T>` and `Subscriber<T>` template classes
- Decoupled communication between components
- Event-driven architecture for price changes, trades, state changes

### 4. **Command Pattern**
- `BaseCommand` hierarchy for all user operations
- Strategy commands and order commands
- Supports undo operations and command queuing

### 5. **Factory Pattern**
- `InstrumentFactory`, `StrategyFactory`, `CommandFactory`
- Centralized object creation with proper configuration
- Type-safe creation based on enums and settings

### 6. **Template Pattern**
- `BaseStrategy<InstrumentType, CommandType>`
- `Orderbook<OD_Type>`, `OrderDepth<Order_Type, Level_Type>`
- `Notifier<T,L,S>`, `Subscriber<T,L>`
- Generic, reusable components with type safety

### 7. **Facade Pattern**
- Manager classes provide simplified interfaces to complex subsystems
- Hides implementation complexity from clients

## Key Architectural Principles

### 1. **Separation of Concerns**
- Clear layer separation: Network, Business Logic, Data, Infrastructure
- Each component has a single responsibility

### 2. **Thread Safety**
- Concurrent data structures (`moodycamel::ConcurrentQueue`, `tbb::concurrent_queue`)
- Atomic operations and proper locking
- Thread-safe manager classes

### 3. **Type Safety**
- Extensive use of templates and strong typing
- Compile-time type checking
- Template specializations for different order book types

### 4. **Performance Optimization**
- Lock-free data structures where possible
- Memory pools and custom allocators
- Efficient message parsing and handling

### 5. **Extensibility**
- Strategy pattern allows easy addition of new trading strategies
- Factory pattern supports new instrument types
- Observer pattern enables new event subscribers

### 6. **Financial Domain Modeling**
- Rich instrument hierarchy (Equity, Future, Option, Warrant, Index)
- Proper handling of financial protocols (ITCH/OUCH)
- Support for complex trading strategies and risk management

This architecture provides a robust, scalable, and maintainable algorithmic trading system with clear separation of concerns, extensive use of design patterns, and proper handling of financial market protocols.