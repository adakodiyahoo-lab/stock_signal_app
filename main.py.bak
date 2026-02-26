#!/usr/bin/env python3
"""
Stock Signal Trading Application
Entry point untuk aplikasi sinyal saham
"""

import argparse
import sys
from pathlib import Path

# Add project root to path
sys.path.append(str(Path(__file__).parent))

from data.data_fetcher import StockDataFetcher
from indicators.technical import TechnicalIndicators
from signals.generator import SignalGenerator, SignalType

def run_cli(symbol: str, period: str = "1y"):
    """Run dalam mode command line"""
    print(f"🔍 Menganalisis {symbol}...")
    
    fetcher = StockDataFetcher()
    generator = SignalGenerator()
    
    try:
        # Ambil data
        df = fetcher.fetch_historical(symbol, period)
        
        # Tambah indikator
        df = TechnicalIndicators.add_all_indicators(df)
        
        # Generate sinyal
        signal = generator.generate_signals(df, symbol)
        
        # Display results
        print("\n" + "="*50)
        print(f"📈 HASIL ANALISIS: {symbol}")
        print("="*50)
        print(f"Sinyal: {signal.signal_type.value}")
        print(f"Harga: ${signal.price:.2f}")
        print(f"Confidence: {signal.confidence:.1%}")
        print(f"\nAlasan: {signal.reason}")
        
        if signal.stop_loss:
            print(f"\n🛑 Stop Loss: ${signal.stop_loss:.2f}")
            print(f"🎯 Take Profit: ${signal.take_profit:.2f}")
        
        print("\n📊 Indikator:")
        for key, value in signal.indicators.items():
            if isinstance(value, (int, float)):
                print(f"  {key}: {value:.2f}")
        
        print("="*50)
        
    except Exception as e:
        print(f"❌ Error: {e}")
        sys.exit(1)

def run_dashboard():
    """Run Streamlit dashboard"""
    import subprocess
    dashboard_path = Path(__file__).parent / "dashboard" / "app.py"
    subprocess.run(["streamlit", "run", str(dashboard_path)])

def main():
    parser = argparse.ArgumentParser(description="Stock Signal Trading App")
    parser.add_argument("--symbol", "-s", help="Kode saham (contoh: AAPL, BBCA.JK)")
    parser.add_argument("--period", "-p", default="1y", help="Periode data (1d, 5d, 1mo, 3mo, 6mo, 1y, 2y, 5y)")
    parser.add_argument("--dashboard", "-d", action="store_true", help="Jalankan dashboard")
    
    args = parser.parse_args()
    
    if args.dashboard:
        run_dashboard()
    elif args.symbol:
        run_cli(args.symbol.upper(), args.period)
    else:
        parser.print_help()
        print("\n💡 Contoh penggunaan:")
        print("  python main.py -s AAPL           # Analisis AAPL")
        print("  python main.py -s BBCA.JK -p 6mo # Analisis BBCA 6 bulan")
        print("  python main.py -d                # Jalankan dashboard")

if __name__ == "__main__":
    main()