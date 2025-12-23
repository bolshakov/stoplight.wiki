Systems are the architectural foundation for Stoplight 6.0--composition roots that own infrastructure and enforce configuration consistency.

[Read the full design document on my blog →]

## The Core Idea

Stoplight has been missing a composition root--a boundary that owns data stores, enforces configuration consistency, and provides scope isolation. Systems fill this gap.

One constraint enables everything: Within a system, the same light name must have the same configuration. This cascades into:
- Safe instance caching (~5x performance)
- Architectural prevention of Memory recreation bug
- Optimization opportunities (specialized store strategies)
- Test isolation without global state pollution

For Most Users: Invisible. 95% of apps won't see systems. The global API continues working:

```ruby
Stoplight.configure { |c| c.data_store = redis }
Stoplight("api").run { call_api }
```

Internally, this uses a default system. You get all the benefits without new complexity.

For Complex Architectures, it providers explicit Boundaries

```ruby
MyApp::PAYMENTS = Stoplight.system(:payments, 
  data_store: redis, 
  threshold: 3
)

MyApp::PAYMENTS.light("stripe").run { charge_card }
```

## Design Questions

I'm seeking feedback on five architectural decisions before finalizing the API:

Three areas where I want feedback:

**1. Naming**

Is "system" the right term? Alternatives considered:
- `Stoplight.scope(:payments, ...)` / `PaymentsScope.light(...)`
- `Stoplight.context(:payments, ...)` / `PaymentsContext.light(...)`
- `Stoplight.boundary(:payments, ...)` / `PaymentsBoundary.light(...)`
- `Stoplight.namespace(:payments, ...)` / `PaymentsNamespace.light(...)`

"System" conveys "subsystem with shared infrastructure" but might overload a common word. Which reads most naturally?

**2. Configuration override rules**

Should lights override system-level observability? For example:

```ruby
MyApp::PAYMENTS.light("stripe", notifiers: [CustomNotifier.new])
```

My instinct: no. Observability is infrastructure--it belongs at the composition root. If you need different notifiers,
create a different system. But I can imagine edge cases where per-light notifiers make sense.

**3. Global configuration**

Should global configuration affect systems:

```ruby
Stoplight.configure do |config|
  config.data_store = Stoplight::DataStore::Memory.new
end
```

No doubt it affects the default system, but what about secondary systems:

```ruby
Payments = Stoplight.system(:payments)
```

Should `Payments` inherit the default data store? My intuition: yes, it should. This would be convenient for users
who want just name isolation, but shared defaults.

**4. System caching**

Should it be possible to request the same system twice (similar to lights):

```ruby
payments1 = Stoplight.system(:payments)
payments2 = Stoplight.system(:payments) # is it the same system? 
```

I think it should not, this will encourage the same set of problems we already have with light creation--config uniqueness,
data store identity, etc. Instead, for the systems API, I suggest an explicit interface:

```ruby
Payments = Stoplight.system(:payments) # assign it to a constant
Payments.light("api") # use later
```

**5. Performance validation**

The caching assumes light creation is expensive enough to justify cache lookup overhead. I expect ~5x improvement based
on profiling, but need benchmarks showing:

- Light creation without caching (baseline)
- Light creation with caching (6.0)
- Cache lookup overhead for repeated access

If numbers don't justify it, systems still solve composition root problems, but we'd reconsider performance claims.

## Why This Matters

This isn't final. I want to validate through discussion before committing to the API for 6.0. Your architectural experience matters--especially if you have:
- Lights isolation request instructions
- Complex test suites with state pollution issues
- Big monolithic application with strict boundaries
- Opinions on API ergonomics

[Read the full design document on my blog →]: https://blog.bolshakov.dev/2025/11/28/stoplight-systems.html
